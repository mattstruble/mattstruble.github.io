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

Forecats began as an upstream Home Assistant integration ([jwardbond/forecats](https://github.com/jwardbond/forecats)). While the original project provided a wonderful concept—rendering weather-themed art of household pets—it was designed for a consumer-grade smart home environment. 

My work on this project was to evolve it from a "plugin" into a robust, autonomous engineering system. That meant decoupling the pipeline from high-level orchestrators, managing resource contention in a multi-tenant GPU environment, solving aesthetic drift through structured prompt engineering, preserving each pet's identity through controlled reference conditioning, and getting the trust boundaries right: what the model's license allows, and what the pipeline is allowed to publish.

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

I solved this by implementing a **Style-Director Contract**. This moves style from a prompt fragment to a structured, first-class data entity. 

Instead of a loose string of adjectives, the pipeline uses a `Style` object that acts as a "medium persona." This persona injects high-priority, non-negotiable directives into the prompt that dictate texture, lighting, and composition rules. To ensure this contract is being honored, I established a "canonical day" testing protocol: a single, unchanging scene is rendered across all curated styles. This allows for a precise, scientific comparison of how the medium affects the output, ensuring that the "Style-Director" is actually controlling the model's aesthetic decisions.

![The canonical day with its weather chip: the day's forecast rendered as a flat parchment chip, numbers column justified.](canonical-day/panel-2026-12-25-weather.png "The canonical day, with the day's weather chip.")

## The Identity Problem: "Two Milos"

The last quality challenge was identity preservation. The pipeline used reference photos so the rendered cats would look like the actual cats—and mostly it did. But some panels rendered both cats as the same cat: Mochi appearing with Milo's white markings. The "two Milos" problem.

Two root causes were hiding behind each other:

1. **Negated identity lines.** Mochi's identity line used negations ("no white markings"). Diffusion models do not handle negation well: the token "white" still injects the feature it was meant to remove. The line meant to protect Milo's markings was painting them onto Mochi.
2. **Static photo order.** The reference photos never rotated with the caption's mention order, so the model's attention consistently anchored on the same identity.

The fix had two levers. First, **mirror wording**: Mochi's line now names Milo's white features feature-for-feature, described as ginger instead—muzzle, chest, paws—so no "white" token appears in his line at all. Negations moved out of the caption and into the model's consistency rules. Second, **caption-order photo passing**: the reference photos now rotate with the identity order, so photo order matches mention order.

The validation was deliberately offline. Rather than testing against the live nightly, I ran a six-day merge batch on the GPU cluster from edited captions and exact inference arguments—per day a baseline arm, a mirror-wording arm, and a conditioning arm, assembled into side-by-side composites. The published panels were never touched by tests; changes only ship to the nightly after a review batch passes owner review.

The flagged panels themselves became the test corpus: each carries a provenance sidecar, so a flagged day can be re-rendered from its exact recorded inputs. A fix is only adopted when a side-by-side of the flagged day shows the same two cats, and the published volume is never touched by test renders.

![Side-by-side comparison of the 2026-12-17 merge batch: the shipped render (left) gives both cats Milo's white markings; the fixed render (right) keeps Mochi uniformly ginger.](two-milos/compare-2026-12-17.png "Left: photos crossed (the bug). Right: photos in caption order (the fix).")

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

Each challenge above gets a full technical write-up:

Each challenge above gets a full technical write-up:

*   [Building a Headless, K8s-Native ML Pipeline with Nix and Open-Meteo](/blog/forecats-orchestration/) — the Nix toolchain, the CUDA stub trap, the inference engine's sharp edges, and the k8s CronJob + local PV design.
*   [Reclaim, Never Preempt: Solving the Preemption Doom Loop in Multi-Tenant GPU Fleets](/blog/forecats-resource-contention/) — the re-prefill measurement, why no queue technology helps, and the reclaim-cost ranking.
*   [The Style-Director Contract: Solving Aesthetic Inconsistency in Generative Art](/blog/forecats-style-contract/) — the probe sequence, the medium persona, and the canonical-day validation protocol.
*   [The Forecast Lied: Deriving a Day's Weather from Hourly Data](/blog/forecats-weather-truth/) — the zombie hourly refresh, the one-pull policy, and the weather composer.
*   [When the Fallback Masquerades as the Model](/blog/forecats-silent-fallback/) — three weeks of table-generated panels, and the rules that stop the next silent failure.

More deep dives from the same project:

*   [The Reference Channel: What Your Photos Are Telling the Model](/blog/forecats-reference-channel/) — reference latents were composing the picture; the binary lever and the grammar of the text side.
*   [One Scene, Two Drawings: Rendering Natively for Every Surface](/blog/forecats-two-renders/) — why one render can't exist at four aspect ratios, and what got deleted with the square.
*   [Derive, Don't Enumerate: Hardening a Trust Boundary](/blog/derive-dont-enumerate/) — five review rounds, three boundaries, and the rule that guards by structure.

And beyond this project:

*   [Nix for AI Workloads: Reproducibility at the Seams](/blog/nix-and-ai/) — the five seams (drivers, sandbox, GC, weights, cluster artifacts) where reproducibility gets engineered.
*   [A Dev Box for the Commute: Standing Up Rex on a Raspberry Pi](/blog/rex-dev-box/) — how this project gets worked on from a phone: the Pi dev box, the session layer, and four deploy war stories.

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
