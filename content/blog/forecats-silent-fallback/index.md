---
title: "Silent Fallbacks in a Nightly Render Pipeline"
description: "For three weeks every daily art panel on my wall was produced by a hardcoded lookup table while the logs reported success. The hunt for how that happened, and the four more silent failures that showed up in the first real week after the fix."
date: 2026-12-03
tags: ["engineering", "debugging", "observability", "silent-failures", "generative-art"]
---

The panel on my wall is generated fresh every morning: a scene brief written by a local LLM, rendered into weather-themed art of my two cats. For three weeks, every one of those panels was actually produced by a hardcoded lookup table.

Nothing failed and nothing errored: the pipeline reported success every night and the panel published every morning, so there was nothing to see. I found it myself, the slow way: I had built the website partly to watch the renders, and one morning I was reviewing the gallery for inconsistencies when I noticed the panels looked samey and the same activity recurring on consecutive days, when the rotation owed each scene a twenty-day gap. I went in expecting a model-quality problem and found a masquerade instead, and the twist is that my own A/B test had been measuring the masquerade the whole time.

![Two cats stealing a pie, rendered in film noir style: the first panel published after the generator's real output was restored.](anchor.png "Published after the fix: the generator's actual output, not the table.")

## The masquerade

The scene brief, the textual description the image model renders, comes from a scene-writing model. Weeks earlier, an A/B comparison had switched that model to its "think" variant, to see whether reasoning first produced better scenes. The comparison ended, and I made a revert to switch back.

The revert edited a comment-anchored string in a config file: a search-and-replace whose search text was a comment line that had itself been edited at some point. The replace matched nothing, changed nothing, and printed success anyway. I trusted the success message, because until that week I had never had a reason not to.

From that night on, three things compounded:

1. Every render sent the brief to the think variant.
2. The think variant spends its token budget on reasoning and returns empty text for the actual answer. I measured it directly afterward: 0/4 parseable briefs at two different token budgets, against 4/4 for the non-think variant at 0.5-0.7s warm.
3. The pipeline received `None`, fell back to the deterministic table keyed by sky and day, and published.

The part that got me was that the A/B "think" arm in the original comparison had also been hitting the fallback table. Which means the comparison never measured the think variant at all, and the day the two arms rendered identically was the day the masquerade became catchable. I had the evidence in front of me and read it as "the variant makes no difference."

What frustrated me most in the autopsy was a measurement I had trusted turning out to be wrong, and a silent failure that one grep could have caught.

## The autopsy

Three changes came out of it, and I still use all three:

* After any targeted config replace, grep for the old value's absence before declaring victory. A string replace that assumes yesterday's comment text can no-op and print success anyway:

```bash
grep -r "old-value" . && echo "STILL THERE" || echo "replaced"
```

* The fallback path now instruments itself. Identical briefs across runs were the only clue I had; a fallback that logs nothing reads as the model being bland. The table now prints its own name into the render's output, so two identical panels read as an outage in the log instead of as a preference:

```python
print(f"scene: table fallback ({why})")
# why = "the model call failed or timed out"
```

* I check the pod env before the code. The values file is what I meant to ship; the pod's environment is what shipped.

## The timeout that expired mid-wake

With the masquerade fixed, two panels a night still fell back to the table. The cause was timing, not correctness.

The model serving the fleet is loaded on demand: a cold model takes roughly 150 seconds to wake and answer its first request. The pipeline's HTTP client stages were constructed with the library's default timeouts, 60 and 120 seconds. So the nightly's first call expired while the model was still loading, the brief that followed timed out against a model that was about to become ready, and the table published. Twice a night, every night.

The library defaults assume a server that's already up. Mine wasn't, so I set the timeouts from what I measured: about 150 seconds to wake. Each stage now gets 300 seconds, inside one overall run deadline with room to spare:

```python
# gateway.py
MODEL_CALL_TIMEOUT_SECONDS = 300.0
```

## The first real week

I never give up, and I never save anything for the swim back — the same mantra that has been this site's subtitle since [2020](/blog/overcoming-self-doubt/). I knew the pipeline was fixable, and whatever it was facing would just need more work to get it to a state I was happy shipping: my wife opening it on Christmas. With real model output flowing again, the first render week surfaced four separate defects, none of them prompt problems:

The caption carried a rule forbidding one category of attire, but the activity generator, a separate model call that writes the clothing, never saw the rule, and dressed a cat accordingly. I moved the rule into the prompt of the stage that actually writes the clothing.

A validation guard meant to reject floating cats used a pattern that also matched "paws waving in the air", a phrase the system's own rotation list produced, so the refusal rate rather than the model was why days fell back to the table. Guards now get adversarial testing against the corpus they will judge, including the corpus they themselves generate.

The answer format grew a field, answers got longer, and the model's output began truncating mid-answer against a fixed `max_tokens`. The strict parser threw the truncated text away and the table published. The output just cut off without saying so, so I added a length check against the cap.

"Vary the place" as an instruction produced nine consecutive days inside one house. The place is now rotated in code and given to the model as a fixed requirement. Also learned the hard way: a rotation list of N entries repeats on day N+k, and nobody notices until the week is longer than the list.

## Final Thoughts

All five incidents share one property: the outputs were plausible, so nothing alerted. A table-driven panel just reads as a bland day, and I'd have called it taste drift too.

The rule I'd hand anyone running a pipeline with fallbacks comes from one specific morning: I saw two panels back-to-back on the site and questioned why they were identical, and that question is the whole post. Instrument the fallback path as loudly as the failure it shields. The fallback table is still there, and it should be: it exists so that a model outage costs a boring panel instead of a broken morning. It just announces itself now, every time it catches something.
