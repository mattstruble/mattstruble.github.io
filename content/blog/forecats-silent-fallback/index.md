---
title: "Silent Fallbacks in a Nightly Render Pipeline"
description: "For three weeks every daily art panel on my wall was produced by a hardcoded lookup table while the logs reported success. The hunt for how that happened, and the four more silent failures that showed up in the first real week after the fix."
date: 2026-12-03
tags: ["engineering", "debugging", "observability", "silent-failures", "generative-art"]
---

The [panel on my wall](/projects/forecats/) is generated fresh every morning from a scene brief written by a local LLM, which is rendered into weather-themed art of my two cats. For three weeks, every one of those panels was actually produced by a hardcoded lookup table.

Nothing failed and nothing errored, the pipeline reported success every night, and the panel published every morning, so there was nothing to see. I found it myself, the slow way: I had built the website partly to watch the renders, and one morning I was reviewing the gallery for inconsistencies when I noticed the panels looked samey and the same activity recurring on consecutive days, when the rotation was supposed to leave twenty days between scenes. I went in expecting a model-quality problem and found a masquerade instead, and my own A/B test had been measuring the table the whole time.

I never give up, and I never save anything for the swim back. That's been this site's subtitle since [2020](/blog/overcoming-self-doubt/), and it's why I wasn't going to ship my wife a frame that lied to her every morning. I knew the pipeline was fixable, and whatever it was facing just needed more work to get it to a state I was happy shipping by Christmas.

![Two cats stealing a pie, rendered in film noir style: the first panel published after the generator's real output was restored.](anchor.png "Published after the fix: the generator's actual output, not the table.")

## The masquerade

The scene brief, the textual description the image model renders, comes from a scene-writing model. Weeks earlier, an A/B comparison had switched that model to its "think" variant, to see whether reasoning first produced better scenes. The comparison ended, and I made a revert to switch back.

The revert edited a comment-anchored string in a config file, meaning a search-and-replace whose search text was a comment line that had itself been edited at some point. The replace matched nothing, changed nothing, and printed success anyway. I trusted the success message, because until that week I had never had a reason not to.

From that night on, three things were happening.

1. Every render sent the brief to the think variant.
2. The think variant spends its token budget on reasoning and returns empty text for the actual answer. I measured it directly afterward and got 0/4 parseable briefs at two different token budgets, against 4/4 for the non-think variant at 0.5 to 0.7 seconds warm.
3. The pipeline received `None`, fell back to the deterministic table keyed by sky and day, and published.

The part that got me was that the A/B "think" arm in the original comparison had also been hitting the fallback table, so the comparison never measured the think variant at all. Both arms were hitting the table, which is why they rendered identically, and I had the evidence in front of me and read it as "the variant makes no difference" until that morning made the masquerade catchable.

What frustrated me most was that a measurement I'd trusted for weeks turned out to be wrong, and that one grep would have caught the whole thing.

## The Fix

Three changes came out of it, and I still use all three.

* After any targeted config replace I now grep for the old value before believing the success message, because a string replace that assumes yesterday's comment text can no-op and print success anyway:

```bash
grep -r "old-value" . && echo "STILL THERE" || echo "replaced"
```

* Identical briefs across runs were the only clue I had, and a fallback that logs nothing looks like a model with no ideas, so I made the table print its own name into the render's output. Two identical panels now read as an outage in the log:

```python
print(f"scene: table fallback ({why})")
# why = "the model call failed or timed out"
```

* I also started checking the pod's environment before the code, since in this case the values file was what I meant to ship and the pod was what actually shipped.

## The timeout that expired mid-wake

With the masquerade fixed, two panels a night still fell back to the table. The model serving the fleet is loaded on demand, and a cold model takes roughly 150 seconds to wake and answer its first request, while the pipeline's HTTP client stages were constructed with the library's default timeouts of 60 and 120 seconds. So the nightly's first call expired while the model was still loading, the brief that followed timed out against a model that was about to become ready, and the table published, twice a night, every night.

The library defaults assume a server that's already up and mine wasn't, so I set the timeouts from what I measured, about 150 seconds to wake. Each stage now gets 300 seconds, inside one overall run deadline with room to spare:

```python
# gateway.py
MODEL_CALL_TIMEOUT_SECONDS = 300.0
```

## The first real week

With real model output flowing again, the first week of renders surfaced four separate defects, none of them prompt problems.

Two of them were rules sitting in the wrong place. The caption carried a rule forbidding one category of attire, but the activity generator, a separate model call that writes the clothing, never saw the rule, and dressed a cat accordingly. I moved the rule into the prompt of the stage that actually writes the clothing. The place had the same problem in reverse, since "vary the place" as an instruction produced nine consecutive days inside one house. The place is now rotated in code and given to the model as a fixed requirement, and I learned along the way that a rotation list of N entries repeats on day N+k, which nobody notices until the week is longer than the list.

A validation guard meant to reject floating cats used a pattern that also matched "paws waving in the air", a phrase the system's own rotation list produced, so days fell back to the table because of my own guard and not because the model misbehaved. I now test guards against the corpus they will judge, including the phrases my own rotation list produces.

The answer format grew a field, answers got longer, and the output started truncating against a fixed `max_tokens` without saying so. The strict parser threw the truncated text away and the fallback caught it, so I added a length check against the cap.

Since the fix the source of every night is readable straight off the gallery's prompt records, because a table scene uses one of the fixed plays and a model scene does not. I added this chart at the end of December. It is every night from November 21 through December 30, newest first, and the table still caught five of the forty:

{{< chart >}}
{
  "type": "bar",
  "data": {
    "labels": ["12-30", "12-29", "12-28", "12-27", "12-26", "12-25", "12-24", "12-23", "12-22", "12-21", "12-20", "12-19", "12-18", "12-17", "12-16", "12-15", "12-14", "12-13", "12-12", "12-11", "12-10", "12-09", "12-08", "12-07", "12-06", "12-05", "12-04", "12-03", "12-02", "12-01", "11-30", "11-29", "11-28", "11-27", "11-26", "11-25", "11-24", "11-23", "11-22", "11-21"],
    "datasets": [
      { "label": "Scene from the model", "data": [1, 1, 1, 1, 1, 1, null, 1, 1, null, 1, 1, 1, 1, null, 1, null, 1, null, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], "borderSkipped": false },
      { "label": "Lookup table", "data": [null, null, null, null, null, null, 1, null, null, 1, null, null, null, null, 1, null, 1, null, 1, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null], "borderSkipped": false }
    ]
  },
  "options": {
    "responsive": true,
    "aspectRatio": 7,
    "scales": {
      "x": { "stacked": true, "grid": { "display": false }, "ticks": { "autoSkip": false, "maxRotation": 90 } },
      "y": { "stacked": true, "display": false, "beginAtZero": true, "max": 1 }
    },
    "plugins": { "legend": { "position": "bottom" } }
  }
}
{{< /chart >}}

## Final Thoughts

All six incidents had the same shape. The outputs were plausible, so nothing alerted, and a table-driven panel just looks like a slow day. I'd have called it taste drift too.

If you run a pipeline with fallbacks, the one thing I'd pass along comes from the morning I saw two panels back to back on the site and questioned why they were identical, which is to instrument the fallback path as loudly as the failure it shields. The fallback table is still there, and it should be, because when the model is down the wall keeps a boring panel and nobody's morning breaks. It just announces itself in the log now, every time it catches something.
