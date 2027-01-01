---
title: "Forecats"
description: "A Christmas gift for my wife: a fully autonomous pipeline that renders our two cats living out the day's weather, on my own GPUs, delivered to an e-ink frame every morning."
date: 2026-12-24
tags: ["engineering", "forecats", "k8s", "nix", "gpu-scheduling", "generative-art"]
cover:
    src: canonical-day/panel-2026-12-25.png
    alt: "Two cats opening presents, rendered in charcoal: rough expressive strokes, heavy smudged textures, monochromatic palette with stark white highlights."
---

# Forecats

![Two cats opening presents on Christmas morning, rendered in charcoal: rough expressive strokes, monochromatic palette, stark white highlights.](canonical-day/panel-2026-12-25.png "The canonical day, rendered in charcoal.")

Here are my two cats:

![Milo](cats/milo.jpg "Milo.") ![Mochi](cats/mochi.jpg "Mochi.")

My wife and I love incorporating them into everything we do, and we buy things that remind us of them. So this Christmas I wanted to build the house something that was all about them, a rendered picture of the two of them living out that day's weather, produced overnight by machines in my house and delivered to the e-ink frame on the wall every morning as a gift for my wife.

Last Christmas I came across jwardbond's [write-up](https://secondthoughts.my/posts/projects/forecats/) and [repo](https://github.com/jwardbond/forecats): a Home Assistant integration that renders weather-themed pictures of his cats, built to impress his wife. In his words it worked but didn't impress her, and he impressed himself instead. This year, remembering it, I knew I wanted to build the same thing for my wife.

His version ran on a cloud image model inside a smart-home plugin. Mine runs on my own hardware with my own models. I do have Home Assistant, but I believe in the unix principle, and I wanted the weather, the model, the schedule and the publish path to all be mine. The cloud API is gone, renders happen on a local open-weight model through a `stable-diffusion.cpp` build pinned by commit, and the plugin became an autonomous pipeline that pulls its own weather, takes the cheapest card on the cluster to bring back, and publishes what passes its checks.

---

## From Integration to Autonomy

I didn't want the render depending on my Home Assistant box staying up. It shouldn't have to. The original integration was tightly coupled to the Home Assistant ecosystem, so a weekend of smart-home maintenance or an API hiccup meant no panel, and HA also couldn't reasonably hold CUDA, the model weights, and the text encoders.

So I moved the pipeline onto its own Nix-managed k8s architecture. The toolchain, from the `stable-diffusion.cpp` binary to the Python environment, is declared and reproducible, and the pipeline runs as a native Kubernetes `CronJob` on the TITANs in my cluster, pulling weather directly from Open-Meteo and managing its own lifecycle. If HA is down for a weekend, the panel still renders.

## Sharing the GPUs

Moving the workload to a shared GPU cluster turned out to be subtler than I expected. My rule ended up being to always take the cheapest card to bring back, whatever it is doing, and I arrived at it the hard way. A reference-conditioned render takes about twelve minutes a rendition{{< footnote >}}reference-conditioned means the
renderer draws from the cats' photos as well as the prompt — the nightly hands
it the prompt, the photos, and today's seed in one call{{< /footnote >}}, but the cluster also serves an active fleet of LLM models for interactive sessions, and the render can't co-tenant, since it peaks at 16.8 GiB of a 24 GiB card, so the card has to be handed over.

My first answer was preemption, and it failed twice. It evicted whatever model it found, which at the time meant the slow-to-start Qwen model instead of one of the cheap review agents, and restoring what I'd evicted took minutes longer than the render itself. And measuring an eviction by reload time was measuring the wrong thing: what an interrupted session actually loses is the client's prompt cache, and rebuilding it runs 54 seconds to 300 depending on the conversation.{{< footnote >}}the cache and the
conversation's KV state are what the client pays to rebuild on the next turn —
that is what the 54-to-300-second range measures{{< /footnote >}} The full measurement and the design that replaced it are in [the reclaim write-up](/blog/forecats-resource-contention/).

What I kept from those failures is the rule the scheduler enforces: a `gpu-job` always takes the card whose model is cheapest to restore, ranked by a declared `reclaimCostSeconds` per model, whatever that model is doing at the time. The agent that lost its model has its request held at the LLM gateway until the model is standing again, and the wall gets its panel either way. My first version waited for a card to go idle instead, and on a busy night that wait ran out and the frame refreshed empty.

## How a Panel Gets Made

The nightly is a chain of small stages, and only two of them talk to a model. Everything else is plain code, which is deliberate, since every line I could write in Python instead of asking for is a line that comes out the same on a rerender.

{{< mermaid >}}
sequenceDiagram
    participant N as Nightly CronJob (01:00 Eastern)
    participant W as Open-Meteo and calendars
    participant L as gemma-4-26b (fleet model)
    participant C as Caption template (no model)
    participant G as sd-cli on a TITAN
    participant F as E-ink frame
    N->>W: Pull today's weather and occasions
    W-->>N: Hourly forecast, up to two occasions
    N->>L: What does this occasion look like? (one call each)
    L-->>N: Concrete nouns for the props and light
    N->>L: Invent today's scene, in today's style
    L-->>N: Activity, Foreground, Background, Composition, Pose, Style
    Note over N,L: A repeated scene is refused and asked once more, then falls to the table
    N->>C: Day, scene, style, reference photos
    C-->>N: The full image prompt
    N->>G: Prompt, photos, today's seed
    G-->>N: Panel and banner PNGs
    N->>N: Composite the weather chip, write the provenance sidecar
    N->>F: Publish before the morning refresh
{{< /mermaid >}}

Prometheus watched the Christmas morning run, and it shows how little of the cluster the nightly needs. The run starts at 06:00 UTC, one in the morning Eastern, and the Christmas one finished 27 minutes later, and the only model the fleet had awake at any point was the one writing the scene, which was up for 17 minutes of it:

{{< chart inline >}}
{
  "type": "bar",
  "data": {
    "labels": ["Nightly run", "gemma-4-26b awake"],
    "datasets": [{ "data": [[0, 27.5], [2, 19]], "borderSkipped": false }]
  },
  "options": {
    "indexAxis": "y",
    "responsive": true,
    "aspectRatio": 4,
    "scales": {
      "x": { "min": 0, "max": 30, "ticks": { "stepSize": 5 }, "title": { "display": true, "text": "Minutes after 06:00 UTC" } },
      "y": { "grid": { "display": false } }
    },
    "plugins": { "legend": { "display": false } }
  }
}
{{< /chart >}}

The first model call is the one I did not expect to need. A calendar says `Diwali`, and an image model needs `oil lamps set in windows, marigold garlands across the doorframe, a rangoli swept flat on the floor`. The pipeline asks the fleet's language model to describe each occasion in those terms, at most two a night, and keeps the answer on the occasion record. Without it the panel merely named the day instead of being about it.

The second call invents the scene. The model is shown the weather, the described occasions, the day's art style, and the twenty scenes before it, and it answers on one line:

{{< codecard title="Scene brief" given="weather, occasions, style, the last twenty scenes" returns="one line the parser accepts, or nothing" lang="text" >}}
```text
Activity: <what the cats are doing>, Foreground: <the cats and their props>,
Background: <where they are, with the weather visible>
Setting: <indoors or outdoors>, TimeOfDay: <day or night>,
Composition: <how the frame is arranged>, Pose: <how the cats are standing>,
Style: <two to four sentences on how the picture is made>

# The first three fields are required. The rest are optional, and the
# scene writer adds Style when the day names a style.
```
{{< /codecard >}}

The parser is strict on purpose. A half answer with no Foreground is a panel of cats standing in a named room, so it counts as no answer. The last twenty scenes are advisory text the model has been free to ignore, so the no-repeat rule is checked again after parsing, and an answer that repeats one already in the window is refused and asked for once more, and a second refusal falls to the lookup table. An answer that puts both cats in the air is refused outright, since a leap mid-render reads as levitation, and the [fallback post](/blog/forecats-silent-fallback/) is about what that table hid for three weeks. Here is the brief the model wrote for 22 December, read back from the published prompt record:

{{< codecard title="Scene brief, 22 December 2026" given="a clear cold night, the stained glass style, the last twenty scenes" returns="one line, shown here broken at its fields, with Setting, TimeOfDay and Composition left out" lang="text" >}}
```text
Activity: Polishing bells
Foreground: Milo is standing on hind legs and reaching for a brass bell wearing a thick crimson scarf,
  while Mochi is crouched low wearing a small gold waistcoat and buffing a silver bell with a tiny cloth
Pose: Milo reaches from the left to lift a bell from the pile while Mochi crouches on the right
  to polish the bell resting on the wood between them
Background: a wooden sideboard with a pile of festive bells, a bowl of pine needles, and a silk ribbon
Style: The scene is composed of translucent, vibrantly colored glass segments held together by thick,
  dark lead cames. Light pours through the subjects, casting colorful, glowing refractions and creating
  a luminous, jewel-toned palette of deep rubies, emeralds, and ambers. Every shape is defined by heavy
  black outlines, and the textures are rendered as smooth, polished surfaces with bright, crystalline
  highlights.
```
{{< /codecard >}}

![Two cats polishing bells as a cathedral stained glass window: the panel this brief became.](gallery/panel-2026-12-22.png "The panel the 22 December brief became.")

The brief gives each cat his own prop and his own side of the frame, which is what keeps two ginger cats from merging into one, and it says what the bells are made of so the renderer has something to paint. The Style field is the part I rewrote most, and there is more on it at the end of this section.

From there no model is involved. The caption stage fills a fixed template with the day, the scene and the cats' identities, and the result is the entire prompt the image model receives. This is the real prompt for 22 December, with the two cats' descriptions and some rules shortened, and cuts marked with `...`:

{{< codecard title="Image prompt, 22 December 2026" given="the brief above, the day, and the two cats" returns="what sd-cli draws from" lang="text" >}}
```text
Today's picture: the 2 cats Polishing bells. Milo is standing on hind legs and reaching for a
brass bell wearing a thick crimson scarf, while Mochi is crouched low wearing a small gold
waistcoat and buffing a silver bell with a tiny cloth Their bodies today: Milo reaches from the
left to lift a bell from the pile while Mochi crouches on the right to polish the bell resting
on the wood between them Style: The scene is composed of translucent, vibrantly colored glass
segments held together by thick, dark lead cames. ...

You are an AI artist creating a daily weather illustration of 2 pet cats, from a weather
forecast and an activity.

The pets:
- milo-01.jpg is Milo: medium-haired orange-and-white tabby ... white muzzle, white chest and
  white paws ... Nicknamed FBI because he never misses anything. ...
- mochi-02.jpg is Mochi: medium-haired ginger-orange tabby ... without Milo's distinctive white
  facial and chest markings ...

You are given 2 input images, one for each cat above. Use them only as a reference for each
cat's face, coat and markings. The pose, the camera and the setting belong to today, not to
the photos.
Rules about who is who:
- Never give Mochi Milo's distinctive white facial and chest markings.
- Never give Milo a pronounced neck mane.
- Do not depict either cat as grey, black, tuxedo or unstriped.

Today is 22 December 2026, at home. The forecast: clear, cool moonlight through the window and
a deep blue sky scattered with stars.
The scene they are in:
Setting: indoors — a wooden sideboard with a pile of festive bells, a bowl of pine needles, and
a silk ribbon
It is night: the sky is the night sky, and every light in the picture is a lamp's or the moon's. ...

The weather happens outside. The scene itself may be set indoors or outdoors, but the rain,
snow or storm belongs out there only, never indoors. ...

Compose the picture as: eye level, close shot.

The art style is cathedral stained glass window.

Make the weather unmistakable in the picture, and keep the scene lively for the time of year.

Rules:
- Only a single image.
- No text anywhere in the picture.
...
```
{{< /codecard >}}

The template is ported from jwardbond's `generate_image()` prompt, after a control render with the same model, seed and photos drew better pictures from his prompt than from mine. The two things his version knew that mine didn't were to name a background, since my scenes never said where the cats were and the model filled the gap with a white void, and to say the weather must be visible rather than only lit. The line about the input photos stops the model from treating them as a picture to edit, which anchors the pose and the room to the photo.

The render itself is one `sd-cli` call per rendition, panel and banner, with the caption as `-p`, the two reference photos as `-r`, a seed derived from the date so a rerender of a day is the same picture, and 20 steps on the euler sampler rather than the 6-step schedule of a distilled model{{< footnote >}}a distilled model is trained to imitate its many-step teacher in a handful of steps, trading a little quality for speed{{< /footnote >}}, since at 6 steps the weather gauge came out unreadable. Then the weather chip is composited on top in code, the provenance sidecar is written with the exact prompt and arguments, and the panel is published to the site and the frame.

The Style field is the part I rewrote most. Early renders came out as outlined cartoons no matter what the day's style said, with "stained glass" rendered as a plain cartoon and charcoal and ukiyo-e as the same passive cats with a different texture. The model treated style as a descriptive adjective in a prompt, which is inherently unstable.

I probed a few captions and found the cause. The caption ended with a bare label, `The art style should be: stained glass`, and "stained glass" rendered as a plain outlined cartoon. The same day, same seed, one term changed to `cathedral stained glass window`: real leaded, backlit glass, on the first try. Adherence tracked the specificity of the term, so the more specific the term was, the closer the render followed it, wherever it sat. Weaving the style into three caption lines instead of one changed nothing, which ruled out dilution and put the problem one layer up, in the scene-brief model that invents the day's picture. It had never been told what the style looked like, so it composed the same generic scene whatever the label said, and the renderer merely repainted it.

So I moved style out of the prompt fragment and into a first-class data entity, a style-director contract. The pipeline carries a `Style` object with concrete directives for how the picture is made, and the scene writer conceives the day in that medium instead of being handed a two-word label. Rendering one canonical day per style is how I check it, since that is the only way to tell whether a style change actually landed.

Two things look like bugs and are on purpose. Strongly transforming styles (monochrome, charcoal, film noir, stained glass) leave the cats warm-colored and recognizable, because the whole point of the system is that tomorrow's panel shows these two cats, and a film noir panel of featureless silhouettes would be technically purer and practically worthless. The caption also forbids text anywhere in the picture, since the old rule that kept a weather box legible kept describing a world where the box exists, which was enough for the model to hallucinate one back.

## Two Milos

The pipeline used reference photos so the rendered cats would look like the actual cats, and mostly it did. But some panels rendered both cats as the same cat, with Mochi appearing with Milo's white markings, which I think of as the two Milos problem.

Samey panels had two causes. The [fallback table](/blog/forecats-silent-fallback/) was one, and this was the other: for weeks the panels looked alike whatever the brief asked for, because the reference photos were composing the picture, not just identifying the cats. The pipeline passed each photo through a second channel: the model definition's preset routes each photo's full VAE latents into the diffusion transformer (the DiT){{< footnote >}}the diffusion transformer is the network that does the denoising in modern image models; latents are the compressed image-space it works in, and the photos' latents are the cats' photos encoded into that space{{< /footnote >}}, so the model received the photos' layout and pose, two sitting cats, as a strong prior no scene brief could outvote. The channel has no strength dial, only on and off, so I verified the off by rendering one caption with one seed both ways, and identity survived on the vision conditioner alone.

Two things were causing it:

1. Negated identity lines. Mochi's identity line used negations ("no white markings"). Diffusion models don't handle negation well: the token "white" still injects the feature it was meant to remove. The line meant to protect Milo's markings was painting them onto Mochi.
2. Static photo order. The reference photos never rotated with the caption's mention order, so the model's attention consistently anchored on the same identity.

I fixed it with two changes. First, mirror wording: Mochi's line now names Milo's white features feature-for-feature, described as ginger instead (muzzle, chest, paws), so no "white" token appears in his line at all. Negations moved out of the caption and into the model's consistency rules. Second, caption-order photo passing: the reference photos now rotate with the identity order, so photo order matches mention order.

I kept the validation offline. Instead of testing against the live nightly I ran a six-day merge batch on the GPU cluster from edited captions and exact inference arguments, with a baseline arm, a mirror-wording arm and a conditioning arm for each day, assembled into side-by-side composites. The published panels were never touched by tests, and a change only reaches the nightly after I review a batch myself.

The flagged panels themselves became the test corpus: each carries a provenance sidecar, so a flagged day can be re-rendered from its exact recorded inputs. A fix is only adopted when a side-by-side of the flagged day shows the same two cats.

Before the figure, one term: the "DiT preset" is the model definition's routing that lets the photos' VAE latents enter the DiT with the denoising, and those latents are the only channel by which the denoiser sees either cat's coat — the two brothers differ in coat alone, which is why the middle arm's withheld latents still drew Milo's white markings onto Mochi.

![Three-arm comparison of the 2026-12-17 merge batch: the shipped render (left) gives both cats Milo's white markings; the middle arm applies the mirror wording with the reference latents withheld; the right arm adds the DiT preset with photos in caption order, and Mochi comes back fully ginger.](two-milos/dit-compare-17.png "Left: what shipped. Middle: mirror line, pass_to_dit=false. Right: mirror line, DiT preset.")

---

## A Lying Chip

One December morning the panel said `Snow falling` beside `HI 12° LO 2°`. It was 11.6°C outside, and the snow was a three-hour window with a 40% peak chance. The provider's daily weather code said snow because it reports the most severe hour, and the chip's entire vocabulary was an eleven-entry map from that one word to a phrase. The pets were dressed for a blizzard.

Fixing it took three changes.

The first was deleting a zombie job. A leftover hourly CronJob from an earlier deployment had been recompositing the card from live weather every hour, fighting the nightly and overwriting its work eleven times a day. I found it by comparing artifacts: the card's pixels disagreed with the render's own provenance record, and a trio of file mtimes at :00:01 pointed at something running on the hour. The e-ink frame can't do partial redraws, so hourly freshness forced a visible full-panel dither cycle every hour. I settled on one pull and one composite for the full day, and the hourly subsystem is gone.

The second was reading data the fetch already requested. The pipeline had been carrying `precipitation_probability_max`, `precipitation_sum` and `precipitation_hours` onto its weather object with no viewer-facing code reading any of them. The day's major weather is now derived from the hourly series: the most severe condition among the hours that actually received precipitation, provided those hours cover at least a fifth of the day, with the peak chance taken inside the precipitating phase rather than the day's maximum.

The third was a certainty ladder with two rungs. Precipitation is stated flat at 60% peak chance or better, hedged with `chance of` below it, and bare percentages never appear on the chip. Three rungs was the alternative; it lost because nobody parses "likely" versus "possible" at 15px on e-ink, and 59% and 61% are the same forecast. The blurb is composed by deterministic code, never a model call: a re-render must reproduce the chip's bytes, and a model asked to name an hour it was never given will invent one.

![The canonical day with its weather chip: the day's forecast rendered as a flat parchment chip, numbers column justified.](canonical-day/panel-2026-12-25-weather.png "The canonical day, with the day's weather chip.")

---

## Auditing What You Ship

Owning the whole pipeline means owning its failure modes, including the privacy ones, and I found two leaks by checking the files the pipeline actually published. The reference photos' EXIF had survived the format conversion in the publish path, so every published photo carried GPS coordinates that resolve to my home address. The provenance sidecar was quieter about it, since it keyed its payload log by fetched URL and had been writing a private calendar feed's credential to an HTTP-served volume every night. I fixed both and moved the probes to run against the output files, so what gets checked is what actually ships rather than what I meant to ship.

---

## Christmas Morning

Today, Forecats is a fully autonomous loop. The nightly CronJob fires at 1:00 Eastern, pulls the weather, picks the day's style, and renders the panel before the e-ink frame refreshes at 5:00. My wife looks at the photos every day. The site lets us view them while visiting family, and it was the debug surface while I was building, one page doing two jobs.

On Christmas morning the frame refreshed, and the picture was there: our two cats, that day's weather, rendered by machines in my house. The months of work were for that moment. It is nice to use the homelab for something we all enjoy together, instead of it only being things that I use.

---

## Deep Dives

Two of these got full technical write-ups:

*   [Reclaiming Idle GPUs Without Preempting Live LLM Sessions](/blog/forecats-resource-contention/) — the seam the render lives in, the re-prefill measurement, the reclaim-cost ranking, and the four failures found in live operation.
*   [Silent Fallbacks in a Nightly Render Pipeline](/blog/forecats-silent-fallback/) — three weeks of table-generated panels while the logs reported success, and the rules that stop the next silent failure.

And beyond this project:

*   [Nix for AI Workloads](/blog/nix-and-ai/) — where the store's reproducibility guarantees stop: the driver, the weights, the garbage collector and the Kubernetes boundary.
*   [A Persistent Agent Session Server on a Pi](/blog/rex-dev-box/), the session layer this project gets worked on from: a Pi running Rex behind Tailscale Serve, declared in one flake.

***

### Gallery

A selection of published panels from December 2026, rendered by the nightly:

| | |
| :---: | :---: |
| ![Two cats jumping badly into puddles on a rain-soaked street, Christmas Eve, in art deco style.](gallery/panel-2026-12-24.png) | ![Two cats polishing bells, rendered as a cathedral stained glass window.](gallery/panel-2026-12-22.png) |
| ![Two cats polishing silver, rendered in claymation style.](gallery/panel-2026-12-20.png) | ![Two cats stealing a pie, rendered in film noir style.](gallery/panel-2026-12-18.png) |
| ![Two cats wearing rain gear, rendered in a Ghibli-inspired style.](gallery/panel-2026-12-15.png) | ![Two cats stacking stolen laundry socks into a tower, rendered as a linocut print with thick carved lines.](gallery/panel-2026-12-12.png) |

Each morning's panel is also delivered to the e-ink frame as a dithered device file{{< footnote >}}the Spectra 6 panel shows only black and white — dithering scatters the dots so areas read as gray{{< /footnote >}}, with the weather chip composited crisp over the dither:

![The e-ink device file: the panel reduced to the Spectra6's two tones, with the weather chip composited undithered over it.](canonical-day/panel-2026-12-25-eink.png "The device file, dithered to two tones.")

***
