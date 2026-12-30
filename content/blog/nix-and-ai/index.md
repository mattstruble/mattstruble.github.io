---
title: "Nix for AI Workloads"
description: "I fell in love with Nix through my dotfiles and extended it to a CUDA render pipeline. The code half of an AI workload pins perfectly; drivers, weights, and the deployment boundary are the other half, and they don't behave."
date: 2026-12-11
tags: ["engineering", "nix", "nixos", "machine-learning", "cuda", "reproducibility"]
---

I fell in love with Nix through my dotfiles. nix-darwin kept my work laptop and my personal laptop identical, and the declarative approach took the guesswork out of keeping anything in sync. It became a godsend on the homelab: instead of lengthy, fragile Ansible scripts, everything was declared, and rebuilding from scratch was never scary because the declaration was the truth. Git kept a permanent ledger of every change, and a broken nightly upgrade was a rollback, not an archaeology dig.

So when it came time to run AI inference on my own hardware, extending that to the render pipeline was the natural move. What I did not expect was how much of AI's reproducibility problem Nix would leave unsolved, and how much debugging the declaration would save when it did. I came in assuming the declaration would cover the whole workload. It covered one third of it: the code. The weights, the drivers, and the sandbox you build in don't behave, and this post is about those three, from a pipeline that renders generative art nightly on CUDA hardware under NixOS.

## The 15-second render that took 1,600 seconds

One night a render that normally takes about 15 seconds took 1,600 of them, exited 0, and produced a correct image, which is exactly how a slow night looks until you notice the number.

The binary links against CUDA, and Nix's sandbox doesn't expose the host's driver by default. `ldd` told the story:

```bash
$ ldd ./sd-cli | grep -i libcuda
libcuda.so.1 => /nix/store/…-cudatoolkit/lib/stubs/libcuda.so
```

That is the stub library: a compile-time shim with no implementation. The binary had silently linked against the stub library and been running on CPU the whole time. The fix is pointing the runtime at the real driver and verifying the resolution changed:

```bash
export LD_LIBRARY_PATH=/run/opengl-driver/lib:$LD_LIBRARY_PATH
ldd ./sd-cli | grep -i libcuda
# libcuda.so.1 => /run/opengl-driver/lib/libcuda.so.1
```

"Built successfully" and "runs on GPU" are two different claims, and only one of them shows up in `ldd`.

I caught this one the same way I caught everything else that month: auditing rendered panels against what I expected, then tracing the error through the logs. The fix was a config change, and that is the part worth keeping. When everything is declared and readable, the debug path is short; the slow part of that night was the discovery, not the repair.

## The weights that wouldn't pin

The store pins code beautifully. Model weights are not in the store; they are gigabytes on a data volume, and none of Nix's guarantees follow them. A model repository can update in place, and when it does, every hash in the configuration stays identical while the behavior changes anyway.

The flag was the part that fooled me. I passed `--steps 8` to cut render time, and every render kept taking exactly as long as it always had. The step count in the saved inference payload never moved: a model-specific sigma preset overrides the flag silently. And a build flag saying "CUDA" turned out to be a claim about compilation, not about the artifact; the check that mattered was looking at the machine code and confirming the GPU architecture was actually in the binary.

So I started pinning the engine by exact commit, treating the weights as untrusted mutable data, and verifying artifacts instead of trusting flags.

Pinning by commit turned out to be more than hygiene. nixpkgs packages stable-diffusion.cpp at a master snapshot, and that snapshot's MiniMax-H3 version detector demands an `audio_patch_proj` tensor that the image-pruned GGUF this pipeline renders with does not carry. The packaged build refuses the weights with "get sd version from file failed" before drawing anything. The packaged engine was cut from a source tree at a date my weights predate, and the name on the package isn't the artifact I needed. Here is the pin, verbatim from the flake:

```nix
let
  # The commit sd-cli is built from, named once so the fetch and the version
  # derived from it cannot disagree.
  rev = "532d2c15c430a785a712b2d94281f04e733008a4";
in
cudaPackages.backendStdenv.mkDerivation (finalAttrs: {
  pname = "sd-cli";
  version = builtins.substring 0 7 rev;

  src = fetchFromGitHub {
    owner = "leejet";
    repo = "stable-diffusion.cpp";
    inherit rev;
    hash = "sha256-rNgLrALVsBVx8S1MX1GiWyfW446OpLYPUwVRbn7d6gY=";
  };

  # The full set mirrors the CMakeCache of the prototype build the panels
  # were validated against.
  cmakeFlags = [
    "-DCMAKE_BUILD_TYPE=Release"
    "-DSD_CUDA=ON"
    "-DSD_BUILD_SHARED_LIBS=OFF"
    "-DSD_BUILD_SERVER=OFF"
    "-DCMAKE_CUDA_ARCHITECTURES=75"
    "-DGGML_CUDA_FA=ON"
    "-DGGML_CUDA_FA_ALL_QUANTS=OFF"
  ];
})
```

The submodule pins ride along the same way: ggml and CUTLASS fetched at the exact commits the validated checkout records, placed over the empty submodule directories in `postUnpack`.

## The store's edge

The store has a hard boundary, and the first time I found it, a hand-built binary that had worked for days failed with "cannot execute: required file not found." Its interpreter pointed at a glibc the garbage collector had removed when the system moved to a newer one; the binary was built inside a transient environment, so nothing rooted its dependencies. Anything built outside a formal derivation dies on its own schedule, long after the build.

The same boundary shows up one level up, where the render engine ships into Kubernetes. The first design threaded store paths through the deployment render, which works, and which forced three separate mechanisms just to keep one store path alive across garbage collection, which should have been the clue that something was wrong: a hand-maintained pin, a CI job to detect its drift, and a manual GC root. The cleaner shape is building the toolchain into an OCI image in the flake and referencing it by digest like every other image, and that is where the deployment is heading.

## The afternoon tax

Separately, and much smaller, building a CUDA binary inside Nix cost me an afternoon of findings that are all the price of the isolation and none of them Nix's fault. The first is the unfree wall. CUDA packages are marked unfree, and `nixpkgs.config.allowUnfree` does not flow into a standalone `nix develop`, because devshells bypass the module system:

```nix
# Evaluates fine inside a NixOS config, fails the unfree check under the flake CLI:
pkgs.mkShell { packages = [ pkgs.cudaPackages.cuda_cudart ]; }
```

The flake CLI needs `--impure` where the `nix-shell` config file does not, and `--impure` drops the lock's guarantees, which is the opposite of why I am here. The rest of the afternoon: a shell entered on bare store paths runs no setup hooks, so `cmake` finds no compiler; the merged toolkit attribute is the one that provides BLAS, not the attribute named after the library; and NixOS has no `/bin/bash`, so a script with that shebang fails from a service context because the interpreter is missing. All of it is findable in an hour if you expect it.

## What Nix buys

The honest ledger, after months of this. What it bought:

* identical rebuilds of every binary and environment
* one language describing the fleet and the pipeline
* instant rollback of the serving host
* devshells cheap enough to specialize per test suite
* a deployment where "works on my machine" is a tautology rather than a hope
* agents that can read my stack: `nix run` hands an agent one-off commands without installing anything into an OS that then needs maintaining, and the declaration is context it can read

What it didn't buy: weights that pin themselves, drivers that announce their mismatches, artifacts that verify their own claims. Those need the discipline above, and they would need it in any system. What Nix changes is where the boundary sits: everything inside it becomes boring, so the debugging attention lands on the edges, which is where the real bugs were anyway.

If I could wave a wand for one more thing, it would be the weights: pinning and installing model gigabytes with the same guarantees the store gives code. Until then, I'd take the trade anyway. And if you run models on plain Linux and have never tried Nix, this is the workload I would point you at. The setup will eat an afternoon, and then it stops eating afternoons.
