---
title: "The Forecast Lied: Deriving a Day's Weather from Hourly Data"
description: "A panel said 'Snow falling' on an 11.6°C day whose snow was a three-hour window at 40% peak chance. Tracing that lie led to a forensics investigation, a deleted subsystem, and a weather composer built on data the pipeline already had."
date: 2026-12-17
tags: ["engineering", "forecats", "data-quality", "debugging", "generative-art"]
---

# The Forecast Lied: Deriving a Day's Weather from Hourly Data

![The canonical day panel with its weather chip: a two-line box stating the day's arc, with a justified HI/LO numbers column.](anchor.png "The chip that states the day's arc, not the provider's one-word summary.")

Every morning, my wall shows a rendered panel of my cats living out that day's weather. One December morning, the panel said `Snow falling` beside `HI 12° LO 2°`. It was 11.6°C outside. The snow the panel committed to was a three-hour window with a 40% peak chance, and by 14:00 the day was clear.

The pets were dressed for a blizzard. The chip had no way to say otherwise, because its entire vocabulary was `weather_words(condition)`: an eleven-entry map over one enum value. The provider said snow, so the wall said snow.

This post is the story of fixing that, and it turned out to be three problems stacked on top of each other: a data problem (the forecast was coarser than the sentence built on it), an architecture problem (an hourly-refresh subsystem was silently fighting the nightly), and a design problem (what should a one-sentence weather summary be allowed to claim?).

## Finding the zombie

The first crack appeared earlier that week, and it was found by forensics rather than by an alert. The wall card showed render-time weather, but the render had run at 03:00 and the card's pixels disagreed with the render's own provenance record. Something else was writing to the card.

The evidence came from three places:

1. **The provenance sidecar vs. the card pixels.** The nightly records what it rendered. The card on the wall showed different numbers. Two artifacts that should agree did not.
2. **A trio of file mtimes written at :00:01.** Not 03:00, when the nightly runs. Every hour, on the hour, something touched the card.
3. **`weather.json` payloads.** Cached weather payloads whose "current" values matched the card exactly, and whose fetch timestamps were hourly.

The culprit was a `forecats-hourly` CronJob from an earlier deployment: a leftover recomposited the card from live current weather every hour, overwriting the nightly's work. The deployment that should have removed it had not pruned it. The nightly and the hourly job were both writing to the same surface, and the hourly one won eleven times a day.

That incident forced a design question the hourly job had been dodging: should the wall show the *current* weather, refreshed hourly, or the *day's* weather, set once?

## The one-pull policy

The answer came from the hardware. The e-ink frame cannot do partial redraws; every refresh is a full-panel dither cycle, slow and visible. A card that carries the live current temperature changes every hour, so hourly freshness forces a full-panel redraw every hour. The frame's most distracting behavior was being caused by the most volatile number on it.

So the policy became: **one pull, one composite, full day.** The frame pulls the device file once after the nightly and holds it all day. The entire hourly-refresh subsystem was deleted, not disabled: the CronJob, the atomic-replace path, the sidecar handoff between writers, the file lock that arbitrated two private writers, the no-change path. Deleting the subsystem removed the zombie's habitat permanently.

The accepted trade is explicit: a day that turns bad after 03:00 shows the 3am story all day, with no correction mechanism. A day-scale card's job is the day's story, not the day's surprises.

With the refresh path gone, the card could finally carry *day-scale* content: Hi, Lo, and a blurb about the day. Which raised the real question: what is the day's weather, when the provider only gives you one word for it?

## The day's weather is not the provider's daily code

Here is the actual data behind the lying panel. The hourly series that day: rain at midnight (2.50mm, 60%), drizzle at 02:00 (0.40mm, 76%), snow 10:00–12:00 (3.2mm, peak 40%), clear from 14:00.

The provider's daily `weather_code` was 71, snow, because that code is the *most severe hour*. A three-hour window had become the day's whole identity on an 11.6°C day.

The painful part: the fetch already requested `precipitation_probability_max`, `precipitation_sum` and `precipitation_hours`, and the pipeline carried them onto its weather object. No viewer-facing code read any of them. The data that would have corrected the sentence was already in the building, sitting unread in the provenance sidecar.

So the fix was not a second API call. It was one extra parameter (`hourly=`) on the request the pipeline already makes, plus code that finally reads the response.

## The derivation rules

The day's major weather is now derived, not inherited:

- **The most severe condition among the hours that actually received precipitation**, provided those hours cover at least a fifth of the day; otherwise the dominant sky. The coverage floor is what stops a one-hour thunderstorm from outvoting twenty overcast hours.
- **The peak chance is taken over the hours inside a precipitating phase, never the day's maximum.** That lying panel's day-max was 88%, in an hour with 0.00mm falling and an overcast code. Taking the day's max would have called the snow "likely" while asserting a certainty the overnight rain did not have.
- **A dry day still gets a sentence** (the dominant sky, not an empty clause), and a day below the coverage floor gets its sky named somewhere in the chip. Otherwise the invariant breaks by the rule that sets the major weather.

And the blurb is composed by deterministic code, never a model call. Two reasons, one soft and one hard: reproducibility (re-rendering a date must reproduce the chip's bytes), and the fact that a model asked to write "chance of snow at 8pm" from `snow, 12°/2°` has no information about 8pm, so it will invent a time and there will be no log saying so.

## The certainty ladder

How confident should one sentence be allowed to sound? The design settled on two rungs at a 60% threshold: precipitation states are stated flat at ≥60% peak chance, hedged with `chance of` below it, and bare percentages never appear on the chip.

Three rungs ("likely" / "possible" / "may") was the alternative, and it lost for two reasons: nobody parses that distinction at 15px on e-ink, and 59% and 61% are the same forecast. The percentages stay off the chip because the numbers column is the instrument, and a probability is a confidence about the day where a time is a fact about it.

One more subtlety: the picture and the chip carry the same noun at two commitment levels. The image renders the committed noun ("snow"); the chip adds the hedge ("chance of snow"). The invariant is that the chip names the day's major weather, so the two surfaces cannot contradict. `chance of snow` over a snow scene reads as calibration. `clearing by afternoon` over a snow scene would read as a bug. A diffusion model cannot render a temporal probability, which is exactly why the hedge lives on the chip and never in the prompt.

## The chronology trap

The first draft put the major weather first, headline-style, for a stable layout. The owner rejected it on reading order: `Chance of snow around noon` over `Rain overnight` parses as a sequence, so the rain reads as happening *after* the snow.

So the event clause runs in chronological order, capped at two phases (the cap replaced a drop-order scheme that turned out to be arithmetically unreachable: after dropping everything droppable, no legal sequence of drops ever reached the width budget), and line two carries the one time word the chip is allowed.

```
HI 12°   Rain then chance of snow
LO  2°   Clearing by 2pm
```

Even the nouns were measured. The existing weather phrases were written for the published page ("Rain, wet ground", "Snow falling") and do not compose into an event clause: the same day measured 475px wide through them against 321px through terse nouns, 59% of the panel against 40%. Terse nouns (`rain`, `snow`) won, and the one-mapping rule survives because `Snow falling` and `snow` are one fact at two lengths, so they cannot contradict each other the way a different condition could.

## What this buys

The wall now tells the truth about the day's shape: phases in order, certainty hedged exactly where the data is uncertain, the one time word on the tail. The lying panel's successor would read `Chance of snow around noon, clearing by 2pm` over a picture of cats eyeing a lightly dusted yard.

The deeper lesson generalizes: **when a summary disagrees with reality, check whether the data to correct it was fetched and never read.** The bug was never in the API. It was in the eleven-entry map standing between a rich hourly series and a one-word enum.

This post is one deep dive into the [Forecats project](/projects/forecats/), alongside its scheduling, style, and orchestration challenges.
