---
title: "Forecats: Autonomous Weather-Themed Pet Art"
description: "A Christmas gift for my wife: a fully autonomous pipeline that renders our two cats living out the day's weather, on my own GPUs, delivered to an e-ink frame every morning."
date: 2026-12-24
tags: ["engineering", "forecats", "k8s", "nix", "gpu-scheduling", "generative-art"]
cover:
    src: canonical-day/panel-2026-12-25.png
    alt: "Two cats opening presents, rendered in charcoal: rough expressive strokes, heavy smudged textures, monochromatic palette with stark white highlights."
---

# Forecats: Autonomous Weather-Themed Pet Art

![Two cats opening presents on Christmas morning, rendered in charcoal: rough expressive strokes, monochromatic palette, stark white highlights.](canonical-day/panel-2026-12-25.png "The canonical day, rendered in charcoal.")

Here are my two cats:

![Milo](cats/milo.jpg "Milo.") ![Mochi](cats/mochi.jpg "Mochi.")

My wife and I love incorporating them into everything we do, and we buy things that remind us of them. So this Christmas I wanted to build the house something that was all about them: a rendered picture of the two of them living out that day's weather, produced overnight by machines in my house and delivered to the e-ink frame on the wall every morning. Forecats is a Christmas gift.

Last Christmas I came across jwardbond's [write-up](https://secondthoughts.my/posts/projects/forecats/) and [repo](https://github.com/jwardbond/forecats): a Home Assistant integration that renders weather-themed pictures of his cats, built in a fit of manic procrastination to impress his wife. It worked, and it impressed himself, which is the best outcome a side project can have. This year, remembering it, I knew I wanted to build the same thing for my wife.

His version ran on a cloud image model inside a smart-home plugin. Mine runs on my own hardware with my own models. I do have Home Assistant, but I believe in the unix principle, and I wanted the whole pipeline to be mine: the weather, the models, the schedule, the publish path. The cloud API is gone, renders happen on a local open-weight model through a `stable-diffusion.cpp` build pinned by commit, and the plugin became an autonomous pipeline that pulls its own weather, schedules itself around the cluster's interactive workload, and publishes what passes its own checks. This page is the chronicle of that build: the architecture move, the GPU contention, the aesthetic and identity problems, the weather lie, and what it costs to own the whole stack.

---

## From Integration to Autonomy

I didn't want the render depending on my Home Assistant box staying up. It shouldn't have to. The original integration was tightly coupled to the Home Assistant ecosystem, so a weekend of smart-home maintenance or an API hiccup meant no panel, and HA also couldn't reasonably hold CUDA, the model weights, and the text encoders.

So I moved the pipeline onto its own Nix-managed k8s architecture. The toolchain, from the `stable-diffusion.cpp` binary to the Python environment, is declared and reproducible, and the pipeline runs as a native Kubernetes `CronJob` on the TITANs in my cluster, pulling weather directly from Open-Meteo and managing its own lifecycle. The consequence I care about is observable: if HA is down for a weekend, the panel still renders.

The engine itself is pinned to the commit the panels were validated against, named once so the fetch and the version string can't disagree about which build this is:

```nix
rev = "532d2c15c430a785a712b2d94281f04e733008a4";
```

## Reclaim, Never Preempt

Moving the workload to a shared GPU cluster introduced a scheduling challenge I didn't expect to be subtle. A reference-conditioned render runs 68-74 seconds with one reference photo and 141-145 with two, but the cluster also serves an active fleet of LLM models for interactive sessions, and the render can't co-tenant: it peaks at 16.8 GiB of a 24 GiB card, so the card has to be handed over.

My first answer was preemption, and it failed twice. It evicted whatever model it found, which at the time meant the slow-to-start Qwen model instead of one of the cheap review agents, and restoring what I'd evicted took minutes longer than the render itself. And measuring an eviction by reload time was measuring the wrong thing: what an interrupted session actually loses is the client's prompt cache, and rebuilding it runs 54 seconds to 300 depending on the conversation. The full measurement and the design that replaced it are in [the reclaim write-up](/blog/forecats-resource-contention/).

What I kept from those failures is the rule the scheduler enforces: a `gpu-job` can claim a card only when nothing is in flight, and when several loaded models are idle it takes the cheapest to restore, ranked by a declared `reclaimCostSeconds` per model. Model pods stay untouched, the render waits its turn, and a missed night costs a missed panel instead of a dead session.

## The Style-Director Contract

Early renders came out as outlined cartoons no matter what the day's style said: "stained glass" rendered as a plain cartoon, charcoal and ukiyo-e as the same passive cats with a different texture. The model treated style as a descriptive adjective in a prompt, which is inherently unstable.

Probes found the real cause. The caption ended with a bare label, `The art style should be: stained glass`, and "stained glass" rendered as a plain outlined cartoon. The same day, same seed, one term changed to `cathedral stained glass window`: real leaded, backlit glass, on the first try. Adherence tracked the specificity of the term, not where it sat in the prompt. Weaving the style into three caption lines instead of one changed nothing, which ruled out dilution and localized the problem one layer up: the scene-brief model invents the day's picture and had never been told what the style looked like, so it composed the same generic scene whatever the label said, and the renderer merely repainted it.

So I moved style out of the prompt fragment and into a first-class data entity, a style-director contract: the pipeline carries a `Style` object with concrete directives for how the picture is made, and the scene writer conceives the day in that medium instead of being handed a two-word label. Rendering one canonical day per style is how I check it. It's the only way to tell whether a style change actually landed.

Two findings shipped as deliberate imperfections. Strongly transforming styles (monochrome, charcoal, film noir, stained glass) leave the cats warm-colored and recognizable on purpose: the whole point of the system is that tomorrow's panel shows *these two cats*, and a film noir panel of featureless silhouettes is technically purer and practically worthless. And the caption forbids text anywhere in the picture: the old rule that kept a weather box legible kept describing a world where the box exists, which was enough for the model to hallucinate one back.

## Two Milos

The pipeline used reference photos so the rendered cats would look like the actual cats, and mostly it did. But some panels rendered both cats as the same cat: Mochi appearing with Milo's white markings. The "two Milos" problem.

A parallel bug surfaced from a different complaint: for weeks the panels were samey, whatever the brief asked for, and the reference photos were composing the picture, not just identifying the cats. The integration passed each photo through a second channel that concatenates its full latents into the diffusion transformer, so the model received the photos' layout and pose, two sitting cats, as a strong prior no scene brief could outvote. The lever is binary, there is no strength dial: with the latent passthrough off, identity survived on the vision conditioner alone, verified by rendering one caption and one seed both ways.

Two root causes were hiding behind each other:

1. Negated identity lines. Mochi's identity line used negations ("no white markings"). Diffusion models don't handle negation well: the token "white" still injects the feature it was meant to remove. The line meant to protect Milo's markings was painting them onto Mochi.
2. Static photo order. The reference photos never rotated with the caption's mention order, so the model's attention consistently anchored on the same identity.

The fix had two levers. First, mirror wording: Mochi's line now names Milo's white features feature-for-feature, described as ginger instead (muzzle, chest, paws), so no "white" token appears in his line at all. Negations moved out of the caption and into the model's consistency rules. Second, caption-order photo passing: the reference photos now rotate with the identity order, so photo order matches mention order.

The validation was deliberately offline. Rather than testing against the live nightly, I ran a six-day merge batch on the GPU cluster from edited captions and exact inference arguments, per day a baseline arm, a mirror-wording arm, and a conditioning arm, assembled into side-by-side composites. The published panels were never touched by tests; changes only ship to the nightly after a review batch passes owner review.

The flagged panels themselves became the test corpus: each carries a provenance sidecar, so a flagged day can be re-rendered from its exact recorded inputs. A fix is only adopted when a side-by-side of the flagged day shows the same two cats, and the published volume is never touched by test renders.

![Three-arm comparison of the 2026-12-17 merge batch: the shipped render (left) gives both cats Milo's white markings; the middle arm applies the mirror wording with the reference latents withheld; the right arm adds the DiT preset with photos in caption order, and Mochi comes back fully ginger.](two-milos/dit-compare-17.png "Left: what shipped. Middle: mirror line, pass_to_dit=false. Right: mirror line, DiT preset.")

---

## A Lying Chip

One December morning the panel said `Snow falling` beside `HI 12° LO 2°`. It was 11.6°C outside, and the snow was a three-hour window with a 40% peak chance. The provider's daily weather code said snow because it reports the most severe hour, and the chip's entire vocabulary was an eleven-entry map from that one word to a phrase. The pets were dressed for a blizzard.

Fixing it took three things.

First, deleting a zombie. A leftover hourly CronJob from an earlier deployment had been recompositing the card from live weather every hour, fighting the nightly and overwriting its work eleven times a day. It was found by forensics, not an alert: the card's pixels disagreed with the render's own provenance record, and a trio of file mtimes at :00:01 pointed at something running on the hour. The e-ink frame can't do partial redraws, so hourly freshness forced a visible full-panel dither cycle every hour; the frame's most distracting behavior was being caused by the most volatile number on it. The policy became one pull, one composite, full day, and the hourly subsystem was deleted rather than disabled.

Second, reading data the fetch already requested. The pipeline had been carrying `precipitation_probability_max`, `precipitation_sum` and `precipitation_hours` onto its weather object with no viewer-facing code reading any of them. The day's major weather is now derived from the hourly series: the most severe condition among the hours that actually received precipitation, provided those hours cover at least a fifth of the day, with the peak chance taken inside the precipitating phase rather than the day's maximum.

Third, a certainty ladder with two rungs. Precipitation is stated flat at 60% peak chance or better, hedged with `chance of` below it, and bare percentages never appear on the chip. Three rungs was the alternative; it lost because nobody parses "likely" versus "possible" at 15px on e-ink, and 59% and 61% are the same forecast. The blurb is composed by deterministic code, never a model call: a re-render must reproduce the chip's bytes, and a model asked to name an hour it was never given will invent one.

![The canonical day with its weather chip: the day's forecast rendered as a flat parchment chip, numbers column justified.](canonical-day/panel-2026-12-25-weather.png "The canonical day, with the day's weather chip.")

---

## Auditing What You Ship

Owning the whole pipeline means owning its failure modes, including the privacy ones. Two leaks were found by measuring what the pipeline actually shipped rather than what I intended it to ship. The reference photos' EXIF survived the format-conversion step in the publish path, so every published reference photo carried GPS coordinates resolving to my home address. And the provenance sidecar keyed its payload log by fetched URL, so the nightly had been publishing a private calendar feed's credential to an HTTP-served volume every night. The probes are now load-bearing, run against the output files rather than the sources.

Both audits produced the same habit: I verify privacy controls on the artifact they produce, and I enumerate every sink a leaked value reaches, not just the one I noticed. This is the tax on running everything yourself: there is no vendor boundary to hide behind, so the leaks are yours to find.

---

## Christmas Morning

Today, Forecats is a fully autonomous loop. Every morning the cluster wakes, checks the weather, consults the Style-Director, renders a panel, and delivers it to the e-ink frame. My wife looks at the photos every day. The site lets us view them while visiting family, and it was the debug surface while I was building: one page, two jobs.

On Christmas morning the frame refreshed, and the picture was there: our two cats, that day's weather, rendered by machines in my house, on hardware I chose, from models I chose. The months of work were for that moment. It is nice to use the homelab for something we all enjoy together, instead of it only being things that I use.

That is the whole point of the homelab, actually. The GPUs, the Nix, the scheduler: none of it matters except what it puts on the wall.

---

## Deep Dives

The two challenges with the most war stories get full technical write-ups:

*   [Reclaiming Idle GPUs Without Preempting Live LLM Sessions](/blog/forecats-resource-contention/) — the seam the render lives in, the re-prefill measurement, the reclaim-cost ranking, and the four failures found in live operation.
*   [Silent Fallbacks in a Nightly Render Pipeline](/blog/forecats-silent-fallback/) — three weeks of table-generated panels while the logs reported success, and the rules that stop the next silent failure.

And beyond this project:

*   [Nix for AI Workloads](/blog/nix-and-ai/) — the five seams (drivers, sandbox, GC, weights, cluster artifacts) where reproducibility gets engineered.
*   [A Persistent Agent Session Server on a Pi](/blog/rex-dev-box/) — the session layer this project gets worked on from: a Pi running Rex behind Tailscale Serve, declared in one flake.

***

### Gallery

A selection of published panels from December 2026, rendered by the nightly:

| | |
| :---: | :---: |
| ![Two cats jumping badly into puddles on a rain-soaked street, Christmas Eve, in art deco style.](gallery/panel-2026-12-24.png) | ![Two cats polishing bells, rendered as a cathedral stained glass window.](gallery/panel-2026-12-22.png) |
| ![Two cats polishing silver, rendered in claymation style.](gallery/panel-2026-12-20.png) | ![Two cats stealing a pie, rendered in film noir style.](gallery/panel-2026-12-18.png) |
| ![Two cats wearing rain gear, rendered in a Ghibli-inspired style.](gallery/panel-2026-12-15.png) | ![Two cats stacking stolen laundry socks into a tower, rendered as a linocut print with thick carved lines.](gallery/panel-2026-12-12.png) |

Each morning's panel is also delivered to the e-ink frame as a dithered device file, with the weather chip composited crisp over the dither:

![The e-ink device file: the panel reduced to the Spectra6's two tones, with the weather chip composited undithered over it.](canonical-day/panel-2026-12-25-eink.png "The device file, dithered to two tones.")

***
