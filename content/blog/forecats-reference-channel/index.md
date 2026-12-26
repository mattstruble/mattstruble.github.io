---
title: "The Reference Channel: What Your Photos Are Telling the Model"
description: "Every daily render showed two cats sitting calmly, whatever the scene brief said. The cause was not the prompt at all: the reference photos were composing the picture through a channel nobody had asked about."
date: 2026-12-26
tags: ["engineering", "generative-art", "image-generation", "debugging", "prompt-engineering"]
---

# The Reference Channel: What Your Photos Are Telling the Model

![Same caption, same seed, rendered both ways: with reference latents passed to the diffusion transformer (left) and with them withheld (right). Identity holds in both.](refs-dit.png "The A/B pair: the pass_to_dit lever is binary, and identity survives turning it off.")

My wall displays a daily generated picture of my two cats acting out the weather. For weeks, the cats in those pictures were calm. Sitting, flanking whatever prop the day's scene mentioned, both at eye level, every single day. The scene brief might ask for one cat hauling a sled while the other builds a fort; the render would show two cats sitting politely near a sled and some pillows.

The obvious suspect is prompt compliance. The actual cause was deeper in the pipeline, and finding it changed how I think about every "reference image" feature I will ever use.

## Reference photos do more than carry identity

The image model accepts reference photos for identity: render *these* cats, not generic cats. The integration passes those photos through two channels, and the second one is the trap.

The first channel is the vision conditioner: a language-vision model reads the photos and injects *who* the cats are into the conditioning. The second channel encodes each photo into latents and concatenates them directly into the diffusion transformer's conditioning. The transformer does not just learn who the cats are. It sees each photo's **full latent: layout, pose, composition**.

My reference photos show two cats sitting. So the diffusion model, on every render, received a strong prior for two sitting cats. No scene brief could outvote it, because the brief was one input and the latents were another, and the latents were louder.

The complaint that led me here was "the panels got samey." The cause was "the photos are directing the scene." Those are very different bugs.

## The lever is binary

The reference-latent passthrough is controlled by a single flag in the reference-image arguments, and there is no strength dial. Turning it off keeps the photos on the vision conditioner (identity survives) and keeps their latents out of the diffusion conditioning (the text regains control of pose and composition).

That all-or-nothing shape shaped the whole decision. A dial would have allowed a careful compromise. A switch demands an experiment and a judgment call, which is healthier: the experiment was one caption and one seed, rendered both ways.

The result is the pair at the top of this post. Same day, same seed, same caption: the cats are recognizably *the* cats in both arms. That was the risk check, and it passed: with the latents withheld, identity survives on the vision conditioner alone. The pose freedom showed up across the following week's re-renders, where days with active briefs finally produced mid-leap and prowling cats instead of sitters.

One more property worth knowing: the model **crashes** rather than degrades if a render runs with zero references. That failure mode quietly settled an architecture question. There is no configuration where the pipeline accidentally renders without the identity channel; the reference photos are load-bearing by construction.

## Identity is the standing risk

Turning the lever off trades a known annoyance for a standing risk: if a future render stops looking like the household's actual cats, the most likely cause is this flag. So the flag lives in the deployment chart as a named value, the change was verified against the real binary rather than documentation, and the check that matters is a human one: does the picture look like the cats?

That is the honest engineering summary of a lot of generative-pipeline work. The knobs are few and blunt, the failure modes are visual, and the acceptance test is the owner's eye.

## The text-side lessons from the same week

Freeing the pose from the photos exposed a second layer: the scene briefs themselves were being written in a dialect the renderer only partially obeys. A rapid series of controlled re-renders taught the grammar:

- **The renderer follows body positions, not activity verbs.** "Hanging lights" rendered as sitting cats holding a strand; what moved the animals was a named body position in the brief's lead sentence ("standing on hind legs, front paws raised and working"), not the verb. Raising CFG made it worse: the props dropped and the sitting stayed.
- **The first subject mentioned draws the left side of the frame.** One cat was always listed first in every data file, so he was always on the left, and the generator reinforced it by writing "reaches from the left" into its own output. Rotating the mention order fixed it, and taught a rule: the first-subject prior *outranks* an explicit pose sentence about sides.
- **Camera language must never mention a body part of an unseen animal.** A composition note reading "over the animals' shoulders" painted a third cat's shoulder into the frame.
- **Describe the color you want, never a range containing the one you got.** "Copper or golden-orange eyes" produced orange; the correction is amber, stated flat.

## The general lesson

A reference image is not metadata about the subject. It is a second prompt, written in the model's strongest language: spatial layout. When a generative system fights its own instructions, check what the conditioning channels are saying before rewriting the instructions.

The fix here was one flag, but finding it required tracing the effect backward through three layers: the render (cats sitting), the brief (asking for action), and finally the conditioning (photos saying *sit*). The bug was never in any layer's output. It was in the assumption about what a "reference" means.

This post is one deep dive into the [Forecats project](/projects/forecats/), alongside its style, scheduling, and weather challenges. The identity failure mode that *motivated* the reference photos in the first place is covered in the project page's ["Two Milos" slice](/projects/forecats/).
