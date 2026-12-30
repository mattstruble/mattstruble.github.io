---
title: "Forecats: Autonomous Weather-Themed Pet Art"
description: "A headless, k8s-native pipeline that transforms daily weather data into high-fidelity, themed pet art, running entirely on local GPU hardware."
date: 2026-12-24
tags: ["engineering", "forecats", "k8s", "nix", "gpu-scheduling", "generative-art"]
cover:
    src: canonical-day/panel-2026-12-25.png
    alt: "Two cats opening presents, rendered in charcoal: rough expressive strokes, heavy smudged textures, monochromatic palette with stark white highlights."
---

# Forecats: Autonomous Weather-Themed Pet Art

![Two cats opening presents on Christmas morning, rendered in charcoal: rough expressive strokes, monochromatic palette, stark white highlights.](canonical-day/panel-2026-12-25.png "The canonical day, rendered in charcoal.")

{{< center-quote >}}
**A headless, k8s-native pipeline that transforms daily weather data into high-fidelity, themed pet art, running entirely on local GPU hardware.**
{{< /center-quote >}}

Forecats is the picture on my wall: my two cats living out that day's weather, rendered overnight on my own GPUs and delivered to an e-ink frame every morning.

The idea and the original implementation are jwardbond's: his [write-up](https://secondthoughts.my/posts/projects/forecats/) and [repo](https://github.com/jwardbond/forecats) describe the version that started all this: a Home Assistant integration on a Raspberry Pi that calls a cloud image model (Gemini), built in a fit of manic procrastination to impress his wife. It worked, and it impressed himself, which is the best outcome a side project can have.

My version keeps the idea and the screen, and changes where it runs and who owns it. The cloud API is gone: renders happen on a local open-weight model, through a `stable-diffusion.cpp` build pinned by commit, on my own GPU cluster. The plugin became an autonomous pipeline that pulls its own weather, schedules itself around the cluster's interactive workload, and publishes only what passes its own trust checks. This page is the chronicle of that fork: the architecture move, the GPU contention, the aesthetic and identity problems, the weather lie, and the license and privacy boundaries.

### Technical Stack
* **Orchestration:** Kubernetes, Nix (for reproducible toolchains and environments)
* **Inference Engine:** `stable-diffusion.cpp` (custom CUDA-enabled build)
* **Logic & Data:** Python, Open-Meteo API, k8s CronJobs
* **Hardware:** Multi-tenant GPU cluster (NVIDIA TITAN RTX)

---

## The Architectural Shift: From Integration to Autonomy

The primary goal was to move the project from a "reactive" state (waiting for Home Assistant to trigger a script) to a "proactive" state (a self-contained, scheduled service). 

The original integration was tightly coupled to the Home Assistant ecosystem. This created a single point of failure: if the smart home server was undergoing maintenance or experiencing API latency, the nightly renders would fail. Furthermore, the heavy dependencies required for high-fidelity rendering (CUDA, specific model weights, and large text encoders) were difficult to manage within a standard Home Assistant environment.

I transitioned the project to a **Nix-managed, k8s-native architecture**. By using Nix, I ensured that the entire toolchain—from the `stable-diffusion.cpp` binary to the Python environment—is reproducible and immutable. The pipeline now runs as a native Kubernetes `CronJob`, pulling weather data directly from Open-Meteo and managing its own lifecycle. This decoupling provides true autonomy; the pipeline is now a resilient, standalone service that is independent of any other service in the house.

## Solving GPU Contention: Reclaim, Never Preempt

Moving the workload to a shared GPU cluster introduced a complex scheduling challenge. A reference-conditioned render is measured at 68-74 seconds with one reference photo and 141-145 with two, but the cluster also serves an active fleet of LLM models for interactive user sessions, and the render cannot co-tenant: it peaks at 16.8 GiB of a 24 GiB card.

A naive preemption strategy—evicting a model to make room for the render—is highly inefficient in a multi-tenant environment. While the model reload itself is relatively fast, the "re-prefill" cost for an active client session is massive, often taking several minutes to recover.

To solve this, I implemented a **"reclaim-on-idle"** scheduling strategy. I categorized workloads into two distinct types:
1.  **`model` pods:** High-priority, interactive services that must never be interrupted.
2.  **`gpu-job` pods:** Low-priority, unattended tasks like the Forecats render.

The scheduler is designed to only allow a `gpu-job` to claim a card if that card is currently idle. If all cards are busy, the job waits. To maximize efficiency, I implemented a **reclaim cost ranking**: if multiple models are loaded but idle, the scheduler calculates a `reclaimCostSeconds` metric for each. It then evicts the "cheapest" model (the one with the lowest reload and re-prefill penalty) to make room for the render. This ensures that interactive workloads are never interrupted.

```mermaid
flowchart TD
    A[New Render Job] --> B{Is any GPU idle?}
    B -- Yes --> C[Claim Card & Render]
    B -- No --> D{Is a model loaded-but-idle?}
    D -- Yes --> E[Evict the cheapest by reclaim cost]
    E --> C
    D -- No --> F[Decline; retry by cadence]
```

## The Aesthetic Problem: The Style-Director Contract

The next challenge was one of quality control. Early iterations suffered from "style drift," where the generative model would prioritize the subject (the pets) over the intended artistic medium (e.g., charcoal, stained glass, or oil painting). The model treated "style" as a descriptive adjective in a prompt, which is inherently unstable.

Probes found the real cause. The caption ended with a bare label, `The art style should be: stained glass`, and "stained glass" rendered as a plain outlined cartoon. The same day, same seed, one term changed to `cathedral stained glass window`: real leaded, backlit glass, on the first try. Adherence tracked the specificity of the term, not where it sat in the prompt. Weaving the style into three caption lines instead of one changed nothing, which ruled out dilution and localized the problem one layer up: the scene-brief model invents the day's picture and had never been told what the style looked like, so it composed the same generic scene whatever the label said, and the renderer merely repainted it.

So I moved style out of the prompt fragment and into a structured, first-class data entity: a **Style-Director Contract**.

Instead of a loose string of adjectives, the pipeline uses a `Style` object that acts as a "medium persona." This persona injects high-priority, non-negotiable directives into the prompt that dictate texture, lighting, and composition rules. To ensure this contract is being honored, I established a "canonical day" testing protocol: a single, unchanging scene is rendered across all curated styles. This allows for a precise, scientific comparison of how the medium affects the output, ensuring that the "Style-Director" is actually controlling the model's aesthetic decisions.

Two findings shipped as deliberate imperfections. Strongly transforming styles (monochrome, charcoal, film noir, stained glass) leave the cats warm-colored and recognizable on purpose: the whole point of the system is that tomorrow's panel shows *these two cats*, and a film noir panel of featureless silhouettes is technically purer and practically worthless. And the caption forbids text anywhere in the picture: the old rule that kept a weather box legible kept describing a world where the box exists, which was enough for the model to hallucinate one back.

## The Identity Problem: "Two Milos"

The last quality challenge was identity preservation. The pipeline used reference photos so the rendered cats would look like the actual cats—and mostly it did. But some panels rendered both cats as the same cat: Mochi appearing with Milo's white markings. The "two Milos" problem.

A parallel bug surfaced from a different complaint: for weeks the panels were samey, whatever the brief asked for, and the reference photos were composing the picture, not just identifying the cats. The integration passed each photo through a second channel that concatenates its full latents into the diffusion transformer, so the model received the photos' layout and pose, two sitting cats, as a strong prior no scene brief could outvote. The lever is binary, there is no strength dial: with the latent passthrough off, identity survived on the vision conditioner alone, verified by rendering one caption and one seed both ways.

Two root causes were hiding behind each other:

1. **Negated identity lines.** Mochi's identity line used negations ("no white markings"). Diffusion models do not handle negation well: the token "white" still injects the feature it was meant to remove. The line meant to protect Milo's markings was painting them onto Mochi.
2. **Static photo order.** The reference photos never rotated with the caption's mention order, so the model's attention consistently anchored on the same identity.

The fix had two levers. First, **mirror wording**: Mochi's line now names Milo's white features feature-for-feature, described as ginger instead—muzzle, chest, paws—so no "white" token appears in his line at all. Negations moved out of the caption and into the model's consistency rules. Second, **caption-order photo passing**: the reference photos now rotate with the identity order, so photo order matches mention order.

The validation was deliberately offline. Rather than testing against the live nightly, I ran a six-day merge batch on the GPU cluster from edited captions and exact inference arguments—per day a baseline arm, a mirror-wording arm, and a conditioning arm, assembled into side-by-side composites. The published panels were never touched by tests; changes only ship to the nightly after a review batch passes owner review.

The flagged panels themselves became the test corpus: each carries a provenance sidecar, so a flagged day can be re-rendered from its exact recorded inputs. A fix is only adopted when a side-by-side of the flagged day shows the same two cats, and the published volume is never touched by test renders.

![Three-arm comparison of the 2026-12-17 merge batch: the shipped render (left) gives both cats Milo's white markings; the middle arm applies the mirror wording with the reference latents withheld; the right arm adds the DiT preset with photos in caption order, and Mochi comes back fully ginger.](two-milos/dit-compare-17.png "Left: what shipped. Middle: mirror line, pass_to_dit=false. Right: mirror line, DiT preset.")

---

## The Weather Problem: A Lying Chip

One December morning the panel said `Snow falling` beside `HI 12° LO 2°`. It was 11.6°C outside, and the snow was a three-hour window with a 40% peak chance. The provider's daily weather code said snow because it reports the most severe hour, and the chip's entire vocabulary was an eleven-entry map from that one word to a phrase. The pets were dressed for a blizzard.

Fixing it took three things.

First, deleting a zombie. A leftover hourly CronJob from an earlier deployment had been recompositing the card from live weather every hour, fighting the nightly and overwriting its work eleven times a day. It was found by forensics, not an alert: the card's pixels disagreed with the render's own provenance record, and a trio of file mtimes at :00:01 pointed at something running on the hour. The e-ink frame cannot do partial redraws, so hourly freshness forced a visible full-panel dither cycle every hour; the frame's most distracting behavior was being caused by the most volatile number on it. The policy became one pull, one composite, full day, and the hourly subsystem was deleted rather than disabled.

Second, reading data the fetch already requested. The pipeline had been carrying `precipitation_probability_max`, `precipitation_sum` and `precipitation_hours` onto its weather object with no viewer-facing code reading any of them. The day's major weather is now derived from the hourly series: the most severe condition among the hours that actually received precipitation, provided those hours cover at least a fifth of the day, with the peak chance taken inside the precipitating phase rather than the day's maximum.

Third, a certainty ladder with two rungs. Precipitation is stated flat at 60% peak chance or better, hedged with `chance of` below it, and bare percentages never appear on the chip. Three rungs was the alternative; it lost because nobody parses "likely" versus "possible" at 15px on e-ink, and 59% and 61% are the same forecast. The blurb is composed by deterministic code, never a model call: a re-render must reproduce the chip's bytes, and a model asked to name an hour it was never given will invent one.

![The canonical day with its weather chip: the day's forecast rendered as a flat parchment chip, numbers column justified.](canonical-day/panel-2026-12-25-weather.png "The canonical day, with the day's weather chip.")

---

## The Trust Problem: Licensing and the Shipped Artifact

Two constraints shaped the pipeline before any of the quality work: the model's license, and what the pipeline was allowed to publish.

**The license bake-off.** The image model runs on hardware it was not designed for and produces art the license follows into the output. The candidate pool was evaluated with one rule: read the LICENSE file, never the metadata tag. One candidate's license excluded the household's country entirely; another permitted the use only with content filtering or human review before display, which is incompatible with an unattended nightly render by design. The selected model's license carried the same territorial exclusion, so the vendor was contacted directly, and written authorization was obtained that excepts exactly one clause: the territorial restriction. Every other obligation still binds, and each one became a named engineering constraint rather than a paragraph in an email: the serving endpoint stays on the private network rather than becoming a public generation API, outputs stay traceable to their inputs through the provenance sidecar, and the served page carries a notice that the images are generated and restricted to personal use, with a reporting address for problems.

**Auditing the artifact, never the intent.** Two privacy leaks were found by measuring what the pipeline actually shipped:

1. **The reference photos' EXIF.** Stripping EXIF from the source photos was asserted, but the format-conversion step in the publish path preserved it: every published reference photo carried GPS coordinates resolving to a home address. The probe is now load-bearing, run against the output files (`exiftool` on the derived artifact), not the source.
2. **The provenance sidecar.** After fixing a refusal that quoted a private calendar feed's URL, the follow-up question was what *else* that value reached. The sidecar keyed its payload log by fetched URL, so the nightly had been publishing a credential to an HTTP-served volume every night. The rule that bought: enumerate every sink a leaked value reaches, not just the one you noticed.

Both audits produced the same discipline: **a privacy control is verified on the artifact it produces, and a fact obtained under one purpose does not quietly transfer to another.**

---

## The Result: A Daily Arc

Today, Forecats is a fully autonomous loop. Every morning, the cluster wakes, checks the weather, consults the Style-Director, and renders a high-fidelity panel that is delivered to an e-ink frame in the house. 

The result is more than just a picture; it is a daily, visual summary of the environment, rendered with a level of consistency and artistic intent that only a purpose-built, autonomous pipeline can achieve.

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
