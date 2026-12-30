---
title: "Reclaiming Idle GPUs Without Preempting Live Sessions"
description: "My first answer to 'how does the nightly render get a GPU' was preemption. A measurement of what interrupting an LLM session actually costs killed that design, and what replaced it is an invariant: no in-flight request is ever interrupted."
date: 2026-12-01
tags: ["engineering", "gpu-scheduling", "k8s", "llm-ops", "resource-contention"]
---

My cluster serves a fleet of large language models for interactive agent sessions, and once a night it also renders a piece of generative art that needs a full card to itself. The render can't share: a reference-conditioned image generation peaks at 16.8 GiB on a 24 GiB card, so the card has to be handed over, not shared.

So the question I set out to answer was: what does "handed over" mean when the card is held by a model serving a 24-hour coding session? My first answer was preemption with a priority tier. Pull the serving pod out, let the render run, the model reloads in about two minutes. A measurement killed that answer, and the design that replaced it turned out to be stronger than any priority scheme I could have written.

![Two cats rendered in film noir: the nightly render that must find a GPU without disturbing anything already running.](anchor.png "A nightly render: a few minutes of GPU that must not disturb anything already running.")

{{< center-quote >}}
**The cost of preempting an LLM session is not the model reload. It is the client's re-prefill, and that is the number you have to measure.**
{{< /center-quote >}}

## The measurement that killed preemption

The intuition behind my preemption design was "the model reloads in about two minutes, so interrupting a session costs two minutes." That measures the wrong thing. What is lost when a serving pod is pulled out from under an in-flight request is the prompt cache and the conversation's KV state, and the client pays to rebuild them on the next turn:

* A partial-prefix divergence on a hybrid model forces a full re-prefill. I measured **54 seconds** for a 7.7k-token prompt.
* The pathological case on this host was **299.2 seconds for 108,857 tokens**. A prompt-cache fix brought it down to 6.6 seconds, but that fix depends on the cache entry surviving, which a pod eviction does not guarantee.

So preempting a coding run to win a GPU costs the run 54 to 300 seconds, to buy a render measured at 68-74 seconds with one reference photo and 141-145 with two. The trade is negative on its own numbers.

There is a subtler point I only saw after the numbers. The render is idempotent and re-runnable; a render that fails can simply be retried the next night. An agent turn that dies mid-stream loses hours of work. The interactive workload doesn't just have higher priority; it has a fundamentally different relationship with failure.

## Why no queue technology helps

Before writing anything custom, I checked the off-the-shelf options, and the answer was structural rather than a feature gap. Kueue, Volcano, and k8s `PriorityClass` all "preempt" by eviction. Flyte has interruptible and resumable WorkSets, but only for jobs your own code checkpoints. Nothing I could deploy suspends an in-flight inference, because the resumable state lives in one process's VRAM. A queue decides who waits; it does not buy resumption.

Flyte was the tool I would actually have wanted, and I rejected it on footprint: Postgres, an object store, an admin service, a console and a data proxy, all of that on a single node, to schedule one three-minute job a day, on top of the only component that actually knows which card is free. If the nightly cadence ever grows past a handful of jobs I will revisit it. For one run a day, the footprint is the argument against.

The conversation continuing after a wake is real, and already built: prefix-cache reuse turned my 299-second resume into 6.6 seconds. But that is a cache property, not a scheduler property, and in-flight generation continuing mid-token does not exist anywhere I could deploy.

## The design: reclaim, never preempt

The accepted design is built around one structural rule: no in-flight request is ever interrupted. Not by priority, not by policy. Structurally impossible. The whole scheduler fits in a few lines of decision logic:

```text
claim(gpu_job):
    if any card is truly idle:            take it
    else rank loaded models by reclaimCostSeconds
        if any model is loaded-but-idle:  evict the cheapest, take it
        else:                             decline; retry within claim budget,
                                          then fall back to cadence
```

"Loaded-but-idle" means the window where an agent has emitted a completion and the harness is executing tools, so nothing is outstanding. The ranking value is a `reclaimCostSeconds` declared per model in the deployment chart: cold start plus a full re-prefill. There is deliberately no budget cap. Take the cheapest idle card whatever it costs, because a card being idle is itself evidence that nobody will pay the restore cost.

Three more decisions fell out of the same rule:

1. **No priority queue.** Two cards and one render a day make the only case a priority queue serves (two waiters for one freed card) rare enough that FIFO is fine.
2. **Missed nights are closed by cadence, not by force.** A CronJob runs every 30 minutes and no-ops once the panel exists, so a starved nightly is retried instead of escalating into eviction. `Skipped` is a first-class pipeline outcome, and a freshness artifact makes a stopped pipeline visible.
3. **The client sees a slow wake, not a crash.** The serving layer's `sendLoadingState` streams loading remarks into the reasoning field while a model reloads, so a reclaimed model's next request looks exactly like any other cold start. Zero client changes.

What follows is everything that design got wrong in live operation. Four failures, and none of them were in the decision logic above.

## The label that read the card as free

The first deployment carried a latent bug that produced the most misleading failure of the whole project. The placement layer's busy-card scan selected pods by a `component=model` label, with a comment explaining that "only model pods count as holding cards." The render pod did not carry that label.

So the scan believed a card was free while the render was running on it, and the scheduler woke a coding model onto the render's card. The model died with a `cudaMalloc` OOM and started crashlooping. Every symptom read like a driver bug: an OOM on a card that should have had room, recurring nightly, never during the day.

The fix added a third workload category: a pod that holds a card without being a fleet model. It appears in the scan, but not in the model roster, the dashboards, or the model-count alerts. The tempting alternative, stamping the model label onto the render pod, would have been worse: it would make a three-minute batch job a fleet model everywhere that label is read.

## Idle is a race the router has to win

Even with correct categories, "idle" has a hole. The idle signal is scraped every 2 seconds, so between observed idle and unload issued, a request can arrive. I tried to close that window in the claiming layer and could not, because the claiming layer does not route traffic. Only the router can, because the router holds the connections and the queue.

The serving layer's unload API is what makes "never interrupt mid-stream" actually true rather than mostly true, and it was missing from the pinned serving binary, which made a version bump a prerequisite. That binary carries every agent's traffic, which made it the riskiest item in the plan, and the reason the bump was scheduled deliberately rather than opportunistically.

## The finished pod that wouldn't leave

One more race, found live twice. A completed render job keeps its pod around for a day after finishing. The busy-card scan counts the card named in a pod's pin, so a finished pod made the scan read a free card as held, pushed the claimer into evicting a warm model unnecessarily, and the evicted model's re-wake could then land on the render's own card.

The fix is procedural as much as technical: any batch driver now deletes finished jobs first and waits for their pods to vanish before claiming.

## The pod that died on its own knife-edge

A memory limit tells the same story from the other side. The render pod ran two weeks on a 12 Gi limit, then started getting OOMKilled. The first kill showed 10.8 GiB of shared memory in the kernel log; a second kill under a raised limit showed 14.7 GiB shared plus 1.2 GiB anonymous.

The diagnosis required knowing how the inference engine holds memory: the model weights live in memfd shared memory, which a cgroup cannot reclaim. The 12 Gi limit had survived two weeks of nightlies only because the host happened to be under memory pressure, so the tmpfs pages swapped out. The moment the host became comfortable, the pod died.

For the next person with an OOMKilled render pod, the reading order matters:

```bash
# Find the kill and read the shared-memory column, not anon-rss
journalctl -k | grep "Killed process"
```

A file-backed OOM is a page-cache problem; a memfd OOM is a limit-sizing problem. Two kills with different shmem totals mean the second load stage had not begun the first time. The new limit, 24 Gi, was sized from the kernel's own numbers rather than from a guess.

## Verified live

The design was verified on the real host with both cards loaded, one serving a long coding session and the other serving concurrent reviewer requests:

* **With cards busy serving**, the claimer waited its full retry budget (five attempts, 15 minutes apart), then declined and left the wall intact. A nightly that overlaps a long working session starves this way. That is the design accepting contention, not a bug: the wall keeps its last panel, and no one's session hiccuped.
* **With models idle-but-loaded**, the claimer evicted by reclaim cost (dropping the most expensive-to-restore model twice), the render published, and every evicted model re-woke on demand afterward. Placement is not pinned per model, so nothing stayed stranded.

## Final Thoughts

The end state is a cluster where the nightly render is a silent background citizen: it takes cards when they are genuinely idle, it waits when they are not, and the interactive fleet never notices it exists.

The one thing I would hand anyone building a scheduler that interrupts interactive work: measure what the client pays on resume (re-prefill, cache rebuild, lost context), not what the server pays on restart. I picked preemption because reload time looked cheap, and reload time was not the cost. The measurement took an afternoon, and it changed the architecture.
