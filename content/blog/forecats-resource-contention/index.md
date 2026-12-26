---
title: "Reclaim, Never Preempt: Scheduling a Nightly GPU Job Around Live Sessions"
description: "How a measurement overturned a design: the cost of preempting an LLM session is not the model reload but the client's re-prefill, and no queue technology can suspend in-flight inference. The reclaim-on-idle design that replaced both assumptions."
date: 2026-12-01
tags: ["engineering", "gpu-scheduling", "k8s", "llm-ops", "resource-contention"]
---

My cluster serves a fleet of large language models for interactive agent sessions, and once a night it also renders a piece of generative art that needs a full card to itself. The render can't share: a reference-conditioned image generation peaks at 16.8 GiB on a 24 GiB card, so the card has to be *handed over*, not shared.

The question was what "handed over" means when the card is held by a model serving a 24-hour coding session. The obvious answer, and the one I originally chose, was preemption with a priority tier. A measurement killed that choice, and the replacement design turned out to be a stronger invariant than any priority system.

![Two cats rendered in film noir: the nightly render that must find a GPU without disturbing the models serving live sessions.](anchor.png "A nightly render: a few minutes of GPU that must not disturb anything already running.")

## The measurement that killed preemption

The intuition behind preemption was "the model reloads in about two minutes, so interrupting a session costs two minutes." That measures the wrong thing. What is lost when a serving pod is pulled out from under an in-flight request is the prompt cache and the conversation's KV state, and the **client** pays to rebuild them on the next turn:

* A partial-prefix divergence on a hybrid model forces a full re-prefill: measured at **54 seconds** for a 7.7k-token prompt.
* The pathological case on this host was **299.2 seconds for 108,857 tokens**, reduced to 6.6 seconds only by a prompt-cache fix, and that fix depends on the cache entry surviving, which a pod eviction does not guarantee.

So preempting a coding run to win a GPU costs the run 54 to 300 seconds. The thing being bought is a render measured at 68-74 seconds with one reference photo and 141-145 with two. The trade is negative on its own numbers: interrupting a session for three minutes to save a job that takes three minutes is paying a five-figure latency bill to avoid a small one.

There is a subtler point. The render is idempotent and re-runnable; a render that fails can simply be retried the next night. An agent turn that dies mid-stream loses hours of work. Those two properties mean the interactive workload doesn't just have higher priority; it has a fundamentally different relationship with failure.

## Why no queue technology helps

Before designing anything custom, I checked whether an off-the-shelf queue could do the job. The answer was structural: every candidate "preempts" by eviction, and none can suspend an in-flight inference, because the resumable state lives in one process's VRAM.

| Technology | What "preemption" actually is |
|---|---|
| Kueue | *"Preemption is the process of evicting one or more admitted Workloads"* |
| Volcano | gang-granularity preemption: *evicts surplus replicas* (and replaces kube-scheduler) |
| k8s `PriorityClass` | preemption = evict the pod |
| Flyte | interruptible/resumable WorkSets, but only for jobs **your own code checkpoints** |

Flyte was also rejected on footprint: Postgres, an object store, an admin service, a console and a data proxy, whose own docs name authentication, ingress, DNS and TLS as the hard parts. All of that, on a single node, to schedule one three-minute job a day, on top of the only component that actually knows which card is free.

The framing that collapsed the whole design: a queue decides who waits. It does not buy resumption. "Suspend and resume" splits into two different things, and only one of them exists. The conversation continuing after a wake is real, and already built (prefix-cache reuse turned a 299-second resume into 6.6 seconds), but that is a cache property, not a scheduler property. The in-flight generation continuing mid-token does not exist anywhere I could deploy.

## The design: reclaim, never preempt

The accepted design is built around one structural rule: no in-flight request is ever interrupted. Not by priority, not by policy. Structurally impossible.

1. **A one-off job claims a card whose model is loaded but idle**: the window where an agent has emitted a completion and the harness is executing tools, so nothing is outstanding.
2. **Candidates are ranked by a declared `reclaimCostSeconds`** per model: cold start plus a full re-prefill, carried as a value in the deployment chart. There is deliberately **no budget cap**: take the cheapest idle card whatever it costs, because a card being idle is itself evidence that nobody will pay the restore cost.
3. **No priority queue.** Two cards and one render a day make the only case a priority queue serves (two waiters for one freed card) rare enough that FIFO is fine. Building priority here would be technology in search of a workload.
4. **Missed nights are closed by cadence, not by force.** A CronJob runs every 30 minutes and no-ops once the panel exists, so a starved nightly is retried by cadence instead of escalating into eviction. `Skipped` is a first-class pipeline outcome, and a freshness artifact makes a stopped pipeline visible.
5. **The client sees a slow wake, not a crash.** The serving layer's `sendLoadingState` streams loading remarks into the reasoning field while a model reloads, so a reclaimed model's next request looks exactly like any other cold start. Zero client changes.

```mermaid
flowchart TD
    A[New gpu-job arrives] --> B{Is any GPU idle?}
    B -- Yes --> C[Claim idle GPU and render]
    B -- No --> D[Rank loaded models by reclaimCostSeconds]
    D --> E{Is any model loaded-but-idle?}
    E -- Yes --> F[Evict the cheapest and render]
    E -- No --> G[Decline this attempt]
    G --> H[Retry within claim budget]
    H -->|Budget exhausted| I[Skipped: wall keeps last panel]
```

## The blind spot

The first deployment carried a latent bug that produced the most misleading failure of the whole project. The placement layer's busy-card scan selected pods by a `component=model` label, with a comment explaining that "only model pods count as holding cards." The render pod did not carry that label.

So the scan believed a card was free while the render was running on it, and the scheduler woke a coding model onto the render's card. The model died with a `cudaMalloc` OOM and started crashlooping. Every symptom read like a driver bug: an OOM on a card that should have had room, recurring nightly, never during the day.

Two lessons came out of it:

* GPU admission must enumerate card holders, not model pods. The fix was a third workload category: a pod that *holds a card* without being a fleet model. It appears in the scan, but not in the model roster, the dashboards, or the model-count alerts.
* The tempting alternative, stamping the model label onto the render pod, would have been worse: it would make a three-minute batch job a fleet model everywhere that label is read.

## "Idle" is a race, and the router is the only one who can win it

Even with correct categories, "idle" has a hole. The idle signal is scraped every 2 seconds, so between observed idle and unload issued, a request can arrive. The claiming layer cannot close that window because it does not route traffic; only the router can, because the router holds the connections and the queue. The serving layer's unload API is what makes "never interrupt mid-stream" actually true rather than mostly true, and it was missing from the pinned serving binary, which made a version bump a prerequisite. That binary carries every agent's traffic, which made it the riskiest item in the plan, and the reason the bump was scheduled deliberately rather than opportunistically.

## The stale-finished-pod trap

One more race, found live twice. A completed render job keeps its pod around for a day after finishing. The busy-card scan counts the card named in a pod's pin, so a *finished* pod made the scan read a free card as held, pushed the claimer into evicting a warm model unnecessarily, and the evicted model's re-wake could then land on the render's own card.

The fix is procedural as much as technical: any batch driver now deletes finished jobs first and waits for their pods to vanish before claiming. In a shared-cluster scheduler, the state of a resource is the union of everything that has ever touched it, and cleanup paths are part of the scheduling algorithm.

## The pod that died on its own knife-edge

A memory limit tells the same story from the other side: a limit is only as good as the numbers it was sized from. The render pod ran two weeks on a 12 Gi limit, then started getting OOMKilled. The first kill showed 10.8 GiB of shared memory in the kernel log; a second kill under a raised limit showed 14.7 GiB shared plus 1.2 GiB anonymous.

The diagnosis required knowing how the inference engine holds memory: the model weights live in memfd shared memory, which a cgroup cannot reclaim. The 12 Gi limit had survived two weeks of nightlies only because the host happened to be under memory pressure, so the tmpfs pages swapped out. The moment the host became comfortable, the pod died on its own knife-edge.

For the next person with an `OOMKilled` render pod, the reading order matters:

```bash
# Find the kill and read the shared-memory column, not anon-rss
journalctl -k | grep "Killed process"
```

A file-backed OOM is a page-cache problem; a memfd OOM is a limit-sizing problem. Two kills with different shmem totals mean the second load stage had not begun the first time. The new limit, 24 Gi, was sized from the kernel's own numbers rather than from a guess, which is the difference between a limit that survives and a limit that has not failed yet.

## Verified live

The design was verified on the real host with both cards loaded, one serving a long coding session and the other serving concurrent reviewer requests:

* **With cards busy serving**, the claimer waited its full retry budget (five attempts, 15 minutes apart), then declined and left the wall intact. A nightly that overlaps a long working session starves this way. That is the design accepting contention, not a bug: the wall keeps its last panel, and no one's session hiccuped.
* **With models idle-but-loaded**, the claimer evicted by reclaim cost (dropping the most expensive-to-restore model twice), the render published, and every evicted model re-woke on demand afterward. Placement is not pinned per model, so nothing stayed stranded.

The end state is a cluster where the nightly render is a silent background citizen: it takes cards when they are genuinely idle, it waits when they are not, and the interactive fleet never notices it exists.
