---
title: "The Style-Director Contract: Getting Art Styles to Come Through"
description: "Art styles were not coming through: 'stained glass' rendered as a plain cartoon. The diagnosis was not a render knob but where the style enters the pipeline, and the fix was a contract that makes the scene writer own the medium."
date: 2026-12-18
tags: ["engineering", "generative-art", "prompt-engineering", "style-control"]
---

Every day, the pipeline renders a scene of my two cats living out that day's weather, in one of a curated set of art styles. And for a while, every style looked the same. "Stained glass" produced a plain outlined cartoon. Charcoal, ukiyo-e, comic book: whatever the label said, the picture was the same passive cats in the same poses with a slightly different texture applied.

My first suspect was the renderer: maybe the model needs more steps, a different sampler, a stronger style weight. All wrong. The diagnosis, after a series of controlled probes, was that style adherence is a scene-invention problem, not a render-knob problem. The style was entering the pipeline at the wrong place, and no knob downstream could fix what upstream had already flattened.

![Two cats polishing bells, rendered as a cathedral stained glass window: leaded outlines, jewel-toned glass, light glowing from behind the panels.](anchor.png "Stained glass, finally coming through: the same probe that failed as a bare label.")

## Three probes

**Probe one: the encoder needs concrete language, not a label.** The caption template ended with a clause like `The art style should be: stained glass`, handing the image model a bare two-word label. The probe that cracked the case: render the same day, same seed, twice, changing only the term. `stained glass` produced the plain outlined cartoon. `cathedral stained glass window` produced actual leaded, backlit glass, on the first try. Adherence tracked the specificity of the term, not where it sat in the prompt. A generic category term loses the style; a specific, heavily-represented phrase survives. This alone explained why some styles always worked: their names happen to be specific.

**Probe two: repetition does nothing.** The next hypothesis was prompt dilution: maybe the style needs more mentions to compete with the subject. So a variant wove the style into three caption lines instead of one, and rendered both at the same seed. Near-identical. Placement and repetition do not move adherence. That negative result saved a month of caption-template refactoring, and it localized the problem: the encoder was not forgetting the style. It never had a style to render.

**Probe three: the scene writer had never been told.** The real issue was one layer up. A scene-brief model invents the day's picture: the activity, the setting, the poses. It had never been told what the style *looked like*, so it composed the same "watching snow" scene regardless of style, and the renderer painted that scene with whatever style signal survived. A scene composed for a generic illustration is *repainted* by stained glass; a scene composed *as* stained glass is something else entirely.

## The contract

The fix is a division of labor I call the style-director contract:

* The day's style enters the scene writer as a **medium instruction**. The scene writer owns *how the picture is made*: it produces a first-class `Style` field of concrete directives, and it conceives the scene in the medium. Asked to write stained glass, it produced: *"thick, dark leaded outlines containing vibrant, translucent jewel-toned glass pieces; light glows from behind the panels"* and a cat described as *"a silhouette of deep navy glass."* That is executable language, not a label.
* I keep the list of curated styles, and the day's seed picks which one the scene writer gets.
* The directives render into the caption under a `How the picture is made:` section, and into the provenance sidecar, so every panel carries the record of what was asked of it.
* **The medium does not move the scene.** One guard clause says the style is the visual language of the whole picture, not the place the scene happens. It earns its place because of a measured failure: unconstrained, stained glass and pixel art both dragged the scene *indoors* ("watching snow through a window") in two of three probes. The medium's native setting competes with the day's setting. With the separation clause plus an explicit outdoors directive on outdoor days, the scene stayed outdoors and still arrived fully reimagined in the medium.

```mermaid
flowchart LR
    W[Day's weather] --> S[Scene writer]
    Y[Curated style for the day] -->|medium instruction| S
    S -->|"Scene + Style directives"| P[Caption builder]
    P --> R[Image model]
    P --> V[Provenance sidecar]
```

## Validation: one canonical day, only the style varying

A contract like this needs evidence, and the evidence is cheap because everything else is held constant. The protocol: pick one canonical day (a snow day, one fixed seed), render it once per style, and vary only the style. Any panel that fails to show its style is an isolated, attributable diff.

Two controlled batches covered 22 styles this way and validated 21 (one, a low-poly 3D style, was pruned). Six more shipped *without* individual renders, added blind on the strength of the specificity rule, which had become predictive enough to trust. Some predicted failure modes never happened: a gilded style stayed outdoors, applying its gold as border and fur rather than turning the scene into an interior; an abstract-action-painting style kept the cats representational. The rule that predicted those outcomes is simple: the more heavily a style is represented in the model's training data, by that specific name, the more reliably it arrives.

## Identity beats style purity

The most interesting finding is a deliberate imperfection. Strongly transforming styles (monochrome, charcoal, film noir, stained glass) arrive *partial*: the world is fully styled, but the cats stay warm-colored and recognizable. At first this reads as the style failing. It is actually the design working: the whole point of the system is that tomorrow's panel shows *these two cats* in today's weather. A film noir panel where the cats are featureless silhouettes is technically purer and practically worthless.

So the contract holds identity as a floor while letting the style own everything else.

## No text anywhere in the picture

One caption rule came out of the same redesign, and it earns its place here because it is about what the caption invites the model to draw. The renders originally included a weather card drawn into the picture. When the rendition set was redesigned, the weather card left the generated images, and the caption rule changed from "keep the weather box legible" to "no text anywhere in the picture". The stronger rule is deliberate: leaving the old rule in place would still describe a world where the box exists, and that invitation is enough for the model to hallucinate it back. A diffusion model drawing temperature digits is a hallucination risk; a graphics library drawing them is a certainty. Where the forecast numbers surface instead took another week to settle, and that story is in [deriving a day's weather from hourly data](/blog/forecats-weather-truth/).

## The residue

One known imperfection survived shipping. The scene writer's answer is parsed with a regex anchored on the field separators. Occasionally the model ends a field with a period instead of a comma before `Style:`, the parser misses it, the Style field gets swallowed into the previous field, and the caption ships with the style name only. Separator tolerance has landed; the remaining work is re-asking when the directives come back empty. When a model and a parser must agree on punctuation, the parser's failure mode is silence, and the sidecar is what makes it visible.

## Final Thoughts

* Style is not an adjective to strengthen. It is an input to the stage that invents the scene.
* A strongly transforming style that erases the subject is a failure of the brief, not the style.

The renderer never changed. The scene writer just finally knew what it was painting.
