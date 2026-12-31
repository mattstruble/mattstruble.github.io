---
title: "Reclaiming Idle GPUs Without Preempting Live LLM Sessions"
description: "How I fit a nightly image render onto GPUs that are busy serving coding agents, without interrupting anyone's session."
date: 2026-12-01
tags: ["engineering", "gpu-scheduling", "k8s", "llm-ops", "resource-contention"]
---

Every night my cluster has to render a new picture of my two cats before the e-ink frame on my wall refreshes in the morning. The problem is that the same cluster serves a fleet of large language models for interactive coding agents, and those sessions run overnight. The render needs a full card to itself, since a reference-conditioned image generation peaks at 16.8 GiB on a 24 GiB card, so the card has to be handed over.

What I wanted was for the render to be invisible to both sides. Agentic coding is bursty, since a coding agent generates, then spends a while executing tools, then generates again, and between a completion and the next prompt the model sits loaded but idle. A few minutes out of an overnight run is a blip, so a render that lands in those gaps and lets the model resume like nothing happened shouldn't be noticeable to the person running the agents or to the morning panel.

The obvious way to get a card is preemption, which means evicting a model, rendering, and letting the model come back. I started there, and it failed for two reasons.

![Two cats rendered in film noir.](anchor.png "A nightly render: a few minutes of GPU on a cluster that never goes idle.")

## The measurement that killed preemption

The first mistake I made was evicting the wrong model. My first implementation evicted whatever model it found, which at the time meant the slow-to-start Qwen model instead of one of the cheap review agents, and bringing Qwen back took minutes longer than the render itself. Every model in my deployment chart now declares its own `reclaimCostSeconds`, which is the cold start plus a full re-prefill, so the scheduler knows what taking the card back actually costs. Two entries from the chart's values files, with their comments lightly trimmed:

```yaml
# swift-qwen3-8-27b.yaml
# The re-prefill, not the load, is what this card costs: 60s to serve again
# plus ~210s to re-read the session the eviction destroys, at the depth a
# coding session actually sits at (measured 2026-11-23).
reclaimCostSeconds: 270

# flash-next-strata-iq4xs.yaml
# 83s of engine and pack, then a full re-prefill of a 128k coding session,
# where strata's prefill falls to ~90 t/s - about 24 minutes end to end.
# It stays under this model's own 1800s idle budget, which is the line a
# reclaim cost may not cross: past it, waiting for the ttl is the cheaper
# way to free the card.
reclaimCostSeconds: 1440
```

The first one loads in a minute and spends the rest of its cost re-reading the session, so for that model the re-prefill is most of the number, which is the mistake I had made by measuring reload time alone. The second is the most expensive card on the host, and at 24 minutes it is the last one the scheduler touches. The chart refuses a figure larger than the model's own idle budget, because past that point waiting for the model to go to sleep on its own is cheaper than evicting it. Here is the whole fleet as the scheduler sees it, using the figures measured on this host:

{{< chart >}}
{
  "type": "bar",
  "data": {
    "labels": ["qwen4-35b-512k", "qwen4-35b-1m", "qwen4-35b", "gemma-4-26b-a4b", "swift-qwen3-8-27b", "flash-next-strata-iq4xs"],
    "datasets": [
      { "label": "reclaimCostSeconds", "data": [43, 43, 81, 110, 270, 1440] }
    ]
  },
  "options": {
    "indexAxis": "y",
    "responsive": true,
    "scales": {
      "x": { "beginAtZero": true, "title": { "display": true, "text": "Seconds to bring the model back" } }
    },
    "plugins": { "legend": { "display": false } }
  }
}
{{< /chart >}}

The small models are cheap because they wake quickly, and the two on the right are the ones whose restore is dominated by re-reading a long session, which is what a first-come eviction used to hit. A 24 minute restore is longer than the whole nightly.

I also measured the wrong thing. My intuition was that the model reloads in about two minutes, so interrupting a session costs two minutes. What is actually lost when a serving pod is pulled out from under an in-flight request is the prompt cache and the conversation's KV state, and the client pays to rebuild them on the next turn.

* A partial-prefix divergence on a hybrid model forces a full re-prefill. I measured 54 seconds for a 7.7k-token prompt.
* The pathological case on this host was 299.2 seconds for 108,857 tokens. A prompt-cache fix brought it down to 6.6 seconds, but that fix depends on the cache entry surviving, and a pod eviction doesn't guarantee that.

So interrupting a coding run to win a GPU costs the run 54 to 300 seconds, to buy a render that takes 68 to 74 seconds with one reference photo and 141 to 145 with two.

The render is idempotent, so a render that fails can be retried the next night, while an agent turn that dies mid-stream loses hours of work.

{{< center-quote >}}
**The cost of preempting an LLM session shows up as the client's re-prefill, and that is the number to measure.**
{{< /center-quote >}}

## Flyte

I use [Flyte](https://flyte.org/) at work, and it was the tool I wanted here, since its WorkSets are interruptible and resumable and it does preemption properly. What ruled it out was the calendar. The render was a Christmas gift, and the time went into panels and testing rather than into running Postgres, an object store, an admin service, a console and a data proxy on one node to schedule a three-minute job a day. The scheduling primitives I could have deployed on the cluster, [Kueue](https://kueue.sigs.k8s.io/), [Volcano](https://volcano.sh/) and Kubernetes [`PriorityClass`](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/), all preempt by eviction, so none of them can suspend an in-flight inference either. Flyte can resume a job, but only one whose code checkpoints itself, and the state I needed to preserve lives in one process's VRAM. If the nightly ever grows past a handful of jobs I will revisit it.

## The design

The design I settled on has one rule, which is that no in-flight request is ever interrupted, and the scheduler is built so that it can't. With that rule the gaps are safe to use, and the decision logic fits in a few lines:

{{< codecard title="claim(gpu_job)" given="the cards the pool holds and each holder's reclaimCostSeconds" returns="a card to run on, or a decline" lang="text" >}}
```text
claim(gpu_job):
    if any card is truly idle:            take it
    else rank loaded models by reclaimCostSeconds
        if any model is loaded-but-idle:  evict the cheapest, take it
        else:                             decline; retry within claim budget,
                                          then fall back to cadence
```
{{< /codecard >}}

"Loaded-but-idle" is the window where an agent has emitted a completion and the harness is executing tools, so nothing is outstanding. The ranking value is the `reclaimCostSeconds` from earlier in this post. There is deliberately no budget cap, so the scheduler takes the cheapest gap whatever it costs, because a card being idle is evidence that nobody will pay the restore cost.

To make that concrete, here is a made-up night with the durations taken from the numbers in this post. Card 0 is holding a long coding session on the most expensive model to restore, and card 1 is holding the cheap reviewer agents, which wake and sleep as the coding agent's tool calls finish. The nightly needs a full card:

{{< chart >}}
{
  "type": "bar",
  "data": {
    "labels": [
      "Flash-Next coding session (card 0)",
      "qwen4-35b reviewers answering (card 1)",
      "qwen4-35b loaded but idle (card 1)",
      "gemma-4-26b writing the scene brief",
      "sd-cli render",
      "qwen4-35b reloading and re-prefilling"
    ],
    "datasets": [
      {
        "label": "Flash-Next coding session",
        "data": [
          [
            0,
            24
          ],
          null,
          null,
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#df8e1d"
      },
      {
        "label": "qwen4-35b reviewers answering",
        "data": [
          null,
          [
            0,
            3
          ],
          null,
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#1e66f5"
      },
      {
        "label": "qwen4-35b reviewers answering",
        "data": [
          null,
          [
            4.5,
            7
          ],
          null,
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#1e66f5"
      },
      {
        "label": "qwen4-35b reviewers answering",
        "data": [
          null,
          [
            9,
            11.5
          ],
          null,
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#1e66f5"
      },
      {
        "label": "qwen4-35b reviewers answering",
        "data": [
          null,
          [
            17.4,
            24
          ],
          null,
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#1e66f5"
      },
      {
        "label": "qwen4-35b loaded but idle",
        "data": [
          null,
          null,
          [
            [
              3,
              4.5
            ],
            [
              7,
              9
            ]
          ],
          null,
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "rgba(30,102,245,0.35)"
      },
      {
        "label": "gemma-4-26b writing the scene brief",
        "data": [
          null,
          null,
          null,
          [
            11.5,
            13.5
          ],
          null,
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#04a5e5"
      },
      {
        "label": "sd-cli render",
        "data": [
          null,
          null,
          null,
          null,
          [
            13.5,
            16
          ],
          null
        ],
        "borderSkipped": false,
        "backgroundColor": "#fe640b"
      },
      {
        "label": "qwen4-35b reloading and re-prefilling",
        "data": [
          null,
          null,
          null,
          null,
          null,
          [
            16,
            17.4
          ]
        ],
        "borderSkipped": false,
        "backgroundColor": "#40a02b"
      }
    ]
  },
  "options": {
    "indexAxis": "y",
    "responsive": true,
    "aspectRatio": 2.2,
    "scales": {
      "x": {
        "min": 0,
        "max": 24,
        "ticks": {
          "stepSize": 2
        },
        "title": {
          "display": true,
          "text": "Minutes"
        }
      },
      "y": {
        "grid": {
          "display": false
        }
      }
    },
    "plugins": {
      "legend": {
        "display": false
      }
    }
  }
}{{< /chart >}}

The scheduler never touches card 0, since bringing Flash-Next back costs 24 minutes. It waits through two short gaps where the reviewers are only paused, because a model that is about to answer again is not a gap, and takes card 1 in the third one. The scene writer wakes on the freed card, the render follows it, and 81 seconds after the render finishes the reviewers' model is loaded again and the next review request picks its conversation back up. What the coding session paid was nothing, and what the reviewers paid was one cold start.

Three more decisions followed from it:

1. No priority queue. Two cards and one render a day make the only case a priority queue serves (two waiters for one freed card) rare enough that FIFO is fine.
2. A missed night is retried by the CronJob's next run rather than escalating into eviction. The job runs every 30 minutes and does nothing once the panel exists, and `Skipped` is a first-class pipeline outcome with a freshness artifact, so a stopped pipeline is visible.
3. A reclaimed model's next request looks like any other cold start. The serving layer's `sendLoadingState` streams loading remarks into the reasoning field while a model reloads, so I didn't need to change any clients.

## The scan that missed the render pod

The design worked on paper, but the first deployment carried a bug that produced the most misleading failure of the whole project. The placement layer's busy-card scan selected pods by a `component=model` label, with a comment explaining that "only model pods count as holding cards." The render pod did not carry that label.

So the scan believed a card was free while the render was running on it, and the scheduler woke a coding model onto the render's card. The model died with a `cudaMalloc` OOM and started crashlooping. Every symptom read like a driver bug: an OOM on a card that should have had room, recurring nightly, never during the day.

I considered stamping the model label onto the render pod instead, but that would have made a three-minute batch job a fleet model everywhere that label is read. So the fix added a third workload category, a pod that holds a card without being a fleet model. It appears in the scan, but not in the model roster, the dashboards, or the model-count alerts.

## Holes in the idle signal

With the categories right, "idle" itself still had two holes. The first was in the signal that told the claimer a card was free. The idle signal is scraped every 2 seconds, so between observed idle and unload issued, a request can arrive. I tried to close that window in the claiming layer and could not, because the claiming layer does not route traffic. Only the router can, because the router holds the connections and the queue. The serving layer's unload API is what makes "never interrupt mid-stream" true, and it was missing from the pinned serving binary, so a version bump was a prerequisite. That binary carries every agent's traffic, so I scheduled the bump instead of doing it ad hoc.

The second hole was finished pods. A completed render job keeps its pod around for a day after finishing, and the busy-card scan counts the card named in a pod's pin, so a finished pod made the scan read a free card as held. That pushed the claimer into evicting a warm model unnecessarily, and the evicted model's re-wake could then land on the render's own card, which happened twice live. Any batch driver now deletes finished jobs first and waits for their pods to vanish before claiming.

## The limit that survived by luck

The scheduler was behaving by then, but the render pod itself ran two weeks on a 12 Gi limit and then started getting OOMKilled. The first kill showed 10.8 GiB of shared memory in the kernel log; a second kill under a raised limit showed 14.7 GiB shared plus 1.2 GiB anonymous.

The diagnosis required knowing how the inference engine holds memory: the model weights live in memfd shared memory, which a cgroup cannot reclaim. The 12 Gi limit had survived two weeks of nightlies only because the host happened to be under memory pressure, so the tmpfs pages swapped out. The moment the host became comfortable, the pod died.

For the next person with an OOMKilled render pod, here is the reading order and the fix it leads to. Find the kill in the kernel log and read the shared-memory column, not anon-rss:

```bash
journalctl -k | grep "Killed process"
```

A file-backed OOM is a page-cache problem and a memfd OOM is a limit-sizing problem, so two kills with different shmem totals mean the second load stage had not begun the first time, and a limit sized from the first kill undersizes the pipeline's real peak. The solution: size the limit from the kernel's own numbers, the observed peak shmem plus the next load stage's resident addition, with margin, which is how I arrived at the 24 Gi limit the pod runs with now.

## Results

I verified the design on the real host with both cards loaded, one serving a long coding session and the other serving concurrent reviewer requests. With both cards busy serving, the claimer waited its full retry budget of five attempts 15 minutes apart, then declined and left the wall intact, so a nightly that overlaps a long working session goes without and the wall keeps its last panel while nobody's session hiccuped. With the models idle but loaded, the claimer evicted by reclaim cost and dropped the most expensive-to-restore model twice, the render published, and every evicted model re-woke on demand afterward. Placement isn't pinned per model, so nothing stayed stranded.

## Final Thoughts

The render now takes cards when they are genuinely idle, waits when they are not, and the reclaimed models wake on demand and pick their conversations back up, at a cost to the coding session of a few minutes it never noticed. If I were starting over I would measure the re-prefill cost first, since that one afternoon of measurement is what changed the architecture. If the nightly ever grows past a handful of jobs a day I will look at Flyte again, and the [Forecats project page](/projects/forecats/) has the rest of the build.
