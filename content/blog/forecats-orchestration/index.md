---
title: "Building a Headless, K8s-Native ML Pipeline with Nix and Open-Meteo"
description: "How I evolved a Home Assistant integration into a robust, autonomous, and k8s-native rendering pipeline using Nix and Kubernetes."
date: 2026-12-24
tags: ["engineering", "k8s", "nix", "gpu-scheduling", "ml-ops"]
---

# Building a Headless, K8s-Native ML Pipeline with Nix and Open-Meteo

![The e-ink device file: the rendered panel dithered to the Spectra6's two tones, with the weather chip composited crisp over it.](anchor.png "The pipeline's end artifact, headed for the e-ink frame.")

Most "smart home" automation is designed for convenience, not reliability. When you build a pipeline that relies on a high-level orchestrator to trigger heavy-duty machine learning workloads, you inherit all of that orchestrator's constraints.

For the Forecats project—a system that renders weather-themed pet art every morning—the original integration was a bottleneck. The pipeline was tethered to the availability of the smart home server, and managing the complex, heavy dependencies required for GPU-accelerated inference (CUDA, large model weights, and specific text encoders) within a consumer-grade environment was fragile.

To build a truly autonomous system, I needed to decouple the orchestration, the environment, and the data fetching into a single, reproducible stack.

## The Architecture: Nix, Kubernetes, and Direct Data

The goal was to create a pipeline that could run entirely on a local GPU cluster, independent of any other service. The solution relies on three pillars:

1.  **Nix for Immutable Environments:** Instead of relying on the host's installed libraries, I used Nix to build a hermetic environment. This ensures that the `stable-diffusion.cpp` binary, its CUDA dependencies, and the Python orchestration logic are identical every time they run, regardless of the host's state.
2.  **Kubernetes for Orchestration:** I moved the execution logic into a k8s `CronJob`. This allows the pipeline to be managed as a critical cluster resource, providing built-in retry logic, resource limits, and scheduling.
3.  **Direct Data Ingest:** To remove the dependency on the smart home API, the pipeline fetches its own context. It queries the Open-Meteo API directly for local weather data, ensuring that the "truth" of the weather is fetched at the moment of execution.

### The Data Flow

The pipeline follows a linear, deterministic path:

```mermaid
flowchart LR
    A[K8s CronJob Trigger] --> B[Nix-built Python Environment]
    B --> C[Fetch Weather via Open-Meteo]
    C --> D[Generate Scene Brief]
    D --> E[Execute sd-cli via CUDA]
    E --> F[Write Render to Local PV]
```

By moving the logic into a Nix-managed container running on Kubernetes, the pipeline is no longer a "script" running on a server; it is a self-contained, reproducible unit of work.

## The Nix Trap: Debugging CUDA Stubs and Interpreter Collection

Building a high-performance GPU binary with Nix provides incredible reproducibility, but it also introduces a unique class of "silent failures." During the development of the Forecats pipeline, I encountered two specific issues that could have cost weeks of debugging: the silent CUDA fallback and the disappearing interpreter.

### The Silent Fallback: The `libcuda` Stub Trap

The most frustrating failure was a performance regression that looked like a slow night. One night, a render that typically took 15 seconds took over 1,600 seconds. The process exited with code `0`, so the pipeline reported success, but the speed was 110× slower than expected.

The culprit was the `libcuda` stub. When building CUDA-enabled binaries, the linker often finds the "stub" version of `libcuda.so` provided by the CUDA toolkit. This stub is designed to allow compilation without a GPU present, but it contains no actual implementation. If the runtime environment doesn't point to the real driver library, the binary will silently fall back to CPU execution.

**The fix:** I resolved this by explicitly setting the `LD_LIBRARY_PATH` to point to the actual driver libraries provided by the host.

```bash
# The fix: ensuring the real driver is visible to the linker at runtime
export LD_LIBRARY_PATH=/run/opengl-driver/lib:$LD_LIBRARY_PATH

# Verification: grep the loaded libraries for the real driver
ldd ./sd-cli | grep -i libcuda
```

### The Disappearing Toolchain: Garbage Collection

The second issue was more ephemeral. A hand-built `sd-cli` binary worked perfectly for several days, only to suddenly fail with a cryptic error: `cannot execute: required file not found`.

Because the binary had been built outside of a formal Nix derivation, its dependencies—including the dynamic linker/interpreter—were not explicitly tracked by the Nix store. The Nix garbage collector, seeing no active derivation claiming those specific paths, swept them away. 

**The fix was to stop building "manually" and start building "declaratively."**

I moved the entire toolchain into a Nix flake. By defining the `sd-cli` build as a formal derivation, I ensured that all dependencies, including the interpreter and the CUDA toolkit, are pinned and protected from garbage collection.

```nix
# Example: Rooting the toolchain in a formal derivation
{
  outputs = { self, nixpkgs }: {
    packages.x86_64-linux.sd-cli = nixpkgs.legacyPackages.x86_64-linux.stdenv.mkDerivation {
      name = "sd-cli";
      # ... build instructions ...
      buildInputs = [ nixpkgs.cudaPackages.cudatoolkit ];
    };
  };
}
```

## The Inference Engine's Sharp Edges

Getting `stable-diffusion.cpp` to run the model correctly involved its own set of traps, none of which announce themselves:

- **Step counts are silently overridden.** Passing `--steps 8` to reduce render time appears to work, but a model-specific sigma preset overrides it: every render runs the preset's step count regardless of the flag. The only symptom is renders taking exactly as long as they always did.
- **Never write the picture prefix into the prompt.** The reference conditioner prepends its own marker to prompts; adding your own double-counts it.
- **A zero-reference render crashes rather than degrades.** The model refuses to run without at least one reference image. That failure mode is a gift in disguise: it makes the identity channel permanent, because there is no configuration where the pipeline accidentally renders without the reference photos.

Each of these was found by watching outputs rather than exit codes, which is the theme of this whole project: a process that exits 0 while doing the wrong thing is worse than a crash, because a crash gets investigated and a wrong-but-successful render gets hung on the wall.

## The Pod That Died on Its Own Knife-Edge

One of the most instructive failures was a memory limit that had "worked" for two weeks and then started killing the render pod. The first OOM kill showed 10.8 GiB of shared memory in the kernel log. A second kill, run under a raised limit, showed 14.7 GiB of shared memory plus 1.2 GiB anonymous.

The diagnosis required knowing something about how the inference engine holds memory: the model weights live in **memfd shared memory, which a cgroup cannot reclaim**. The 12 Gi pod limit had survived two weeks of nightlies only because the host happened to be under memory pressure, so the tmpfs pages swapped out. The moment the host became comfortable, the pod died on its own knife-edge.

The debugging steps, for the next person with an `OOMKilled` render pod:

```bash
# Find the kill and read the shared-memory column, not anon-rss
journalctl -k | grep "Killed process"
```

A file-backed OOM is a page-cache problem; a memfd OOM is a limit-sizing problem. Two kills with different shmem totals mean the second load stage had not begun the first time. The new limit (24 Gi) was sized from the kernel's own numbers rather than from a guess, which is the difference between a limit that survives and a limit that has not failed yet.

## The Orchestration: K8s, CronJobs, and the Local PV

With the environment stabilized and the binary reproducible, the final piece of the puzzle was the orchestration. The goal was to manage the lifecycle and storage of the renders within the cluster.

### The Problem: Scheduling and Persistence

Running a heavy, long-running job in a shared cluster presents two primary challenges: **reliable timing** and **durable storage**.

Standard Kubernetes `Jobs` are designed for tasks that run once and exit. For a nightly task, we need the scheduling intelligence of a `CronJob`. However, the second challenge is more subtle: where does the output go? In many cloud-native environments, the default is to write to remote object storage (like S3) or a network-attached file system (NFS). 

For the Forecats pipeline, both were suboptimal. Remote storage introduced unnecessary network latency and potential failure points for a process that is already resource-intensive. NFS, while convenient, often introduces locking issues and performance overhead that can interfere with high-speed disk I/O required during the rendering and post-processing stages.

### The Solution: CronJobs and Local Persistent Volumes

I addressed these challenges by combining the scheduling power of Kubernetes with the performance of local storage.

1.  **The CronJob Controller:** I implemented the pipeline as a Kubernetes `CronJob`. This allows us to define a precise schedule and provides built-in retry logic.
2.  **Local Persistent Volumes (PV):** To ensure high-speed, reliable storage, I used a **Local Persistent Volume**. Unlike a network share, a Local PV is tied to the physical disk of the node where the pod is running. This provides the low-latency I/O necessary for handling large model weights and high-resolution image renders.

To manage the lifecycle of these images, I implemented a simple pruning mechanism within the pipeline: the job checks the age of the files in the PV and removes anything older than a defined threshold, preventing the local disk from filling up over time.

```yaml
# Simplified snippet of the Forecats CronJob
apiVersion: batch/v1
kind: CronJob
metadata:
  name: forecats-nightly
spec:
  schedule: "0 3 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: renderer
            image: local-registry/forecats-pipeline:latest
            volumeMounts:
            - name: render-storage
              mountPath: /data/renders
          volumes:
          - name: render-storage
            persistentVolumeClaim:
              claimName: forecats-local-pvc
          restartPolicy: OnFailure
```

## Conclusion

By combining Nix-built environments, Kubernetes orchestration, and local storage, the Forecats pipeline has evolved into a truly autonomous system. It no longer relies on the "hope" that a script will run or that a network share will be available. Instead, it operates as a predictable, self-healing part of the cluster infrastructure.

This post is one deep dive into the [Forecats project](/projects/forecats/); the project page covers the scheduling and style challenges this pipeline had to solve alongside orchestration.
