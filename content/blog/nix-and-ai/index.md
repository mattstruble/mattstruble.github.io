---
title: "Nix for AI Workloads: Reproducibility at the Seams"
description: "Nix pins your code perfectly. AI workloads are code plus weights plus drivers, and only one of those three behaves. A field report of the five seams where reproducibility actually has to be engineered."
date: 2026-12-11
tags: ["engineering", "nix", "nixos", "machine-learning", "cuda", "reproducibility"]
---

# Nix for AI Workloads: Reproducibility at the Seams

Every machine learning environment I ran before Nix had the same failure mode: it worked until it didn't, and "didn't" meant some library had drifted against some other library, on some host, in some environment I could no longer reconstruct. Nix fixes that, genuinely. My GPU render pipeline's toolchain is pinned to the commit level, and rebuilding it today produces the same binary it produced months ago.

But Nix pins *code*. An AI workload is four things: code, model weights, drivers, and the sandbox you build in. Only the code behaves. The other three are where reproducibility actually gets engineered, usually one expensive debugging session at a time. This post is a field report of those seams, from a pipeline that renders generative art nightly on CUDA hardware under NixOS, deployed through the same flake that manages the rest of my fleet.

## Seam one: the driver lies by omission

The worst bug Nix + CUDA ever handed me was silent. A render that normally took about 15 seconds took 1,600, exited 0, and produced a correct image. A 110x penalty that looked exactly like a slow night.

The cause: the binary linked against CUDA found the **stub library**, a compile-time shim with no implementation, resolved it at runtime, logged one quiet line saying so, and fell back to CPU. Nix's sandbox doesn't see the host's driver by default, so "built successfully" and "runs on GPU" are two different claims.

```bash
# Point the runtime at the real driver, then verify the resolution
export LD_LIBRARY_PATH=/run/opengl-driver/lib:$LD_LIBRARY_PATH
ldd ./render-binary | grep -i libcuda
```

The lesson generalizes past CUDA: **when a build system isolates you from the host, verify the artifact talks to the host.** A process that exits 0 while doing the wrong thing is worse than a crash, because a crash gets investigated and a slow-but-correct result gets accepted.

## Seam two: the build sandbox is a tax you pay in findings

Building a CUDA binary inside Nix taught me four things in one afternoon:

1. **CUDA packages are marked unfree**, and the flake CLI reads that environment variable through a mechanism that requires `--impure`. The config file that fixes this for `nix-shell` does not fix it for `nix build`. Two enforcement points, two workarounds.
2. **A shell on bare store paths runs no setup hooks.** Drop into a shell with the compiler package as a bare path and `cmake` cannot find a compiler or make, because the environment hooks that wire them up never ran.
3. **Package names inside the CUDA package set are not the names you expect.** The merged toolkit attribute is what provides BLAS; the attribute named after the library does not exist. Discovering this costs one failed configure step.
4. **NixOS has no `/bin/bash`.** A script with that shebang fails from a service context with "No such file or directory" while the file plainly exists, because the *interpreter* is the missing part. Invoke `bash script.sh` and move on.

None of these are Nix's fault. All of them are the price of the isolation that makes Nix worth using, and all of them are findable in an hour if you expect them.

## Seam three: garbage collection vs. long-lived artifacts

A hand-built binary worked for days, then failed with "cannot execute: required file not found." The binary's interpreter path pointed at a glibc that the garbage collector had removed when the system moved to a newer one. The binary had been built inside a transient environment, so nothing rooted its dependencies.

The fix is a discipline, not a command: **root the toolchain before building anything that has to survive.** Anything built outside a formal derivation dies on its own schedule, long after the build, pointing at a file that no longer exists. The model weights, meanwhile, survived untouched, because they live as ordinary data outside the store. That asymmetry is the next seam.

## Seam four: weights are not code

The store pins code beautifully. Model weights are not in the store, they are gigabytes on a data volume, and they carry none of Nix's guarantees:

- A model repository can update in place. Your configuration's hashes all stay identical; the behavior changes anyway.
- Packaging lags the models. The packaged inference engine in nixpkgs was cut from a source tree weeks before the model I needed gained support there. I pin the engine by exact commit instead, which is the Nix-native answer, but it means accepting that some packages are forks-with-dates rather than names.
- Flags lie. A step-count flag I passed was silently overridden by a model-specific preset; every render ran the preset's step count regardless. And a build flag saying "CUDA" is a claim about compilation, not about the artifact: the verification that mattered was inspecting the compiled binary and confirming the GPU architecture was present in the machine code.

So the workflow that emerged: **pin the engine by commit, treat weights as untrusted mutable data, and verify artifacts, not flags.** "It built" is a claim about the compiler. "It runs the right math on the right hardware" is a claim about the artifact, and only the artifact knows.

## Seam five: from store paths to the cluster

The pipeline's render engine ships into Kubernetes, and the first design threaded store paths through the deployment render. That works, and it creates a subtle retention coupling: a running pod needs its store path to survive garbage collection, and a *system generation is not a reference to paths merely mentioned in its scripts*. The workaround machinery this forced into existence told the story by itself: a hand-maintained pin that drifted silently, a CI job to detect the drift, and a manual garbage-collection root to keep the path alive. Three mechanisms, maintaining one omission.

The cleaner shape is to build the toolchain into an OCI image in the flake, push it to a registry, and reference it by digest like every other image. Retention moves from "whatever a generation happens to root" to the registry, which is an artifact store with real semantics. Rollback still works, because the digest is pinned in the values. The lesson is not "store paths bad"; it is that **the store's boundary is the host, and everything past that boundary wants different artifacts.**

## Devshells are the test rig

One more practical note, because it bit repeatedly: two test suites in the same repo could not share one invocation, because their test fixtures shadowed each other through same-named conftest modules. The answer was one development shell per suite, selected by flake attribute, each carrying exactly that suite's environment. Nix makes per-suite environments so cheap that "run the tests in the environment that fits them" stops being a compromise and becomes the default.

## What Nix actually buys

The honest ledger, after months of this:

**Bought:** identical rebuilds of every binary and environment; one language describing the fleet and the pipeline; instant rollback of the serving host; devshells cheap enough to specialize per test suite; a deployment where "works on my machine" is a tautology rather than a hope.

**Not bought:** weights that pin themselves; drivers that announce their mismatches; artifacts that verify their own claims. Those need the discipline described above, and they would need it in any system, Nix or not. What Nix changes is where the boundary sits: everything inside the boundary becomes boring, so all your debugging attention lands on the seams, which is where the real bugs live anyway.

The fleet side of this, standing up a NixOS dev box that agent sessions run against, is covered in [A Dev Box for the Commute](/blog/rex-dev-box/), and the pipeline this post draws from is covered end to end in the [Forecats project](/projects/forecats/).
