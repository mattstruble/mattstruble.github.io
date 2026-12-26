---
title: "One Scene, Two Drawings: Rendering Natively for Every Surface"
description: "One render can't exist at four aspect ratios. Cropping the square produced a banner that landed on the faces 'hardly ever'. The fix: two native renders from one scene brief, and the deletion of everything that pretended otherwise."
date: 2026-12-10
tags: ["engineering", "generative-art", "image-generation", "pipeline-design"]
---

# One Scene, Two Drawings: Rendering Natively for Every Surface

![Two cats painting ornaments in watercolor, rendered natively at 800x480, the e-ink frame's exact aspect.](panel.png "The first native panel to publish: 800x480, no text anywhere.")

My art pipeline serves four surfaces: an e-ink frame on the wall (800x480), a dashboard header banner (3:1), a gallery thumbnail, and the archive. For weeks, all four were derived from a single 1024x1024 square render, and the banner in particular told the whole story of why that doesn't work: it was a 3:1 crop of a square, which means two-thirds of the picture was thrown away, and a heuristic anchored the crop that landed on the cats' faces "hardly ever."

The fix looks small in a changelog and was actually a design inversion: **the nightly now renders two images natively from one scene brief**, and everything that pretended one drawing could serve four shapes was deleted.

## Why cropping was never going to work

A diffusion model cannot render one drawing at four aspect ratios. The same seed at different dimensions produces different latents, which is to say: different drawings. So "render natively at each shape" does not mean "the same picture four ways." It means several *different drawings of the same scene brief*, one per surface that matters.

Accepting that reframed the cost question. The question was never "how do we crop efficiently," but "which shapes are worth drawing at all?" Two survived: the panel, because the e-ink frame is the primary surface and deserves native pixels; and the banner, because a 3:1 band cut from a square composition is not a banner, it is a region.

Everything else is derived and cheap: the thumbnail comes from the panel, and the device file (a dithering pass for the frame) operates on the panel.

![The banner from the same night: rendered natively at 1536x512 from the same scene brief, a different drawing composed for the band.](banner.png "The first native banner: 3:1, composed for the band, not cropped.")

## What the two-native-renders design looks like

The nightly makes two native renders, each with a per-render composition clause, sharing the day's seed:

- **Panel, 800x480.** The e-ink display's exact aspect. It becomes the wall: the viewer page, the gallery history, the thumbnail source. The old square was deleted, not deprecated, together with its "compose for a square" caption rule and the entire banner-crop machinery, including the anchor constant that tried to guess where the faces were. The pair at the top of this post is the first nightly that published under this design.
- **Banner, 1536x512.** Rendered natively at 3:1. Verified against the real binary at that exact shape before committing to it: identity held at the band, the scene filled the width without edge crowding, and a fallback size was provisioned in case the model degraded at the aspect (it never was needed).

The provenance record carries both renders' full inference payloads, and the gallery lists every rendition of a day. When something looks wrong in the archive, the record answers which drawing produced it.

## The crop machinery that died with the square

Deleting the square deleted more than the image size. A square "compose for a square" rule in the caption template. A publish-stage crop with a hard-coded anchor constant trying to keep the banner on the faces. A device-side crop from square to the frame's 5:3. Each existed to reconcile one drawing with four surfaces, and each was a place where the pipeline *guessed* instead of *knew*.

The replacement principle: **every surface gets a drawing composed for it, or a cheap derivation of one that was.** No guesses in the publish path.

## One rule about text, learned the hard way

The renders originally included a weather card drawn into the picture. When the rendition set was redesigned, the weather card left the generated images, and the caption's rule changed from "keep the weather box legible" to the stronger "no text anywhere in the picture." That asymmetry is deliberate: leaving the old rule in place invites the model to hallucinate the box back, because the caption would still be describing a world where it exists.

Where did the weather go? Out of the generated images, deliberately, and nowhere else yet. The caption rule changed from "keep the weather box legible" to "no text anywhere in the picture," and where the forecast numbers will surface instead is an explicitly deferred decision. The pipeline already has a dormant overlay stage that draws with a graphics library after rendering, deterministic and pixel-perfect, and it is the leading candidate mechanism for whatever comes next. A diffusion model drawing temperature digits is a hallucination risk; a drawing library drawing them is a certainty.

## The general lesson

The expensive mistake was structural: one artifact pressed into service for many surfaces accumulates reconciliation machinery, and the machinery starts to feel load-bearing. It never is. The reconciliation code was compensating for a decision ("render once, crop everywhere") that no longer earned its cost.

When a derived asset keeps disappointing, the question worth asking is not "how do I crop better" but "should this surface have its own native artifact?" The answer is sometimes yes, and the moment you accept it, a surprising amount of code becomes deletable.

This post is one deep dive into the [Forecats project](/projects/forecats/), alongside its style, scheduling, and weather challenges.
