---
title: "Derive, Don't Enumerate: Hardening a Trust Boundary"
description: "Five review rounds, three boundary fixes, and one lesson: every enumerated guard is a second copy of a taxonomy the code already holds, and the copies drift. The fix is structural, not a longer list."
date: 2026-12-02
tags: ["engineering", "security", "code-review", "api-design", "python"]
---

# Derive, Don't Enumerate: Hardening a Trust Boundary

There is a pattern of bug fix that feels rigorous and is secretly a time bomb. It looks like this: a security or correctness boundary fails on an input shape nobody anticipated, so you enumerate the shapes you now know about and handle each. The fix passes review. Three weeks later it fails on the next shape, one entry past your list.

I paid for this pattern five times in a row before I understood it, during a large review pass on my image-generation pipeline. The review produced twenty-four findings across three trust boundaries. Every one of the boundary fixes was first written as an enumeration, and every enumeration failed again within two review rounds, on the gap next to the gap.

This post is about the alternative, and about why enumerations fail in a way that is structural rather than careless.

## The three boundaries, and how each list failed

The pipeline ingests untrusted-ish data: model gateway responses that may be malformed, feed URLs that carry credentials, and text fields destined for a public page. Each got hardened in the review, and each first fix was a list.

**Boundary one: parsing gateway responses.** The parse could throw several exception types depending on where the malformed JSON betrayed you. The first fix: catch the known tuple of exception types. The next review round found `AttributeError` one link past the tuple, raised by a navigation step nobody had guessed could fail. The repair-and-regress cycle had begun.

**Boundary two: scrubbing credentials from URLs.** A fetched feed URL carries authentication inline, and anything derived from that URL gets published. The first fix: a hand-written set of URL components to scrub. The next round found the scheme, then the port position, then percent-encoded spellings, each one component past the set.

**Boundary three: printable text on published strings.** A test listed the failure shapes it had seen. The next round produced a shape its author had never imagined, which the fixture list could not represent.

And a fourth failure mode that deserves its own mention: **the fix messages kept lying.** The refusal text claimed an accepted-set of schemes that was broader than what the code actually accepted. A message that classifies input must be derived from the same set the code branches on, or it goes stale in the very commit that changes the branching. That claim went false twice before it was made to come from the code's own constant.

## The rule: guard by structure

After the third round of fixing the fixes, the pattern was clear enough to state as a rule: **the boundary is guarded by structure, not by a list.**

The three rewrites:

- The gateway parse became **total navigation with a single catch at the boundary**, whose contract is "never raises." Nothing inside needs to anticipate failure shapes, because nothing inside is allowed to escape.
- The credential scrub became **derived from the URL parser's own decomposition**: every part the parser identifies, plus its alternate spellings, is scrubbed by construction. A component cannot be forgotten because there is no list to forget from.
- The printable rule moved **into the constructors of the text objects themselves**, so every published string crosses it whether or not the code path that produced it knows the rule exists.
- The test that guards the scrub **derives its fixtures from the same list the scrub consumes**, so adding a key to one fails the other. The test and the code cannot disagree, because they read one source.

```mermaid
flowchart LR
    U[Untrusted input] --> P[Structure that owns the taxonomy]
    P -->|"derives"| G[Guard]
    P -->|"derives"| M[Refusal message]
    P -->|"derives"| T[Test fixtures]
    U -.->|bypasses nothing| G
```

## Why enumerated guards fail structurally

The reason is not that people forget to update lists. It is that **every enumerated guard is a second copy of a taxonomy that the code it guards also holds.** The URL is already decomposed into components by the parser; a hand-listed scrub set is a re-typing of that decomposition from memory. The two copies drift, and they drift in the dangerous direction: the code learns a new component, the list does not, and the boundary silently narrows.

There is a formulation I keep coming back to: *a check that three hand-written lists agree is a fourth list to maintain.* Reconciliation code is not verification. It is another copy.

A derived guard, by contrast, cannot drift in one place only. When the taxonomy grows, the guard grows, the message grows, and the test grows, all from the same change. That is the property to optimize for at a trust boundary: not that the guard is clever, but that it is structurally incapable of disagreeing with the code it guards.

## When a list is fine

Honesty requires the boundary of the rule itself. Enumeration is fine when the taxonomy is small, stable, and owned by you: a fixed enum in your own codebase, a protocol with three defined states. The rule is about boundaries that face *untrusted input shapes*, where the taxonomy belongs to the attacker and to the world, not to you. There, every list is a snapshot of last quarter's attacks.

The corollary for code review: when you see a fix that adds the fifth item to a hand-maintained set at a boundary, the review comment is not "add the sixth item." It is "derive the set."

## The meta-lesson: fixes need review too

One more finding from the same episode, because it compounds: the review that produced these findings was run against the fix commits themselves, three deep-sweep rounds over the review response, and it caught eleven regressions and incompletenesses *in the fixes*. Fixes written under review pressure are exactly the code most likely to be sloppy, because they are written to close a finding rather than to solve a problem.

So the loop that finally converged was: finding, fix, re-review of the fix, fix of the fix, until the guards were derived and the finding count stayed at zero across two sweeps. Expensive. But every round after the first was cheaper than the incident the boundary would eventually have allowed.

This post is one deep dive into the [Forecats project](/projects/forecats/), alongside its style, scheduling, and weather challenges.
