---
title: "Nix for AI Workloads"
description: "I fell in love with Nix through my dotfiles and extended it to a CUDA render pipeline. The code half of an AI workload pins perfectly; drivers, weights, and the deployment boundary are the other half, and they don't behave."
date: 2026-12-11
tags: ["engineering", "nix", "nixos", "machine-learning", "cuda", "reproducibility"]
---

I fell in love with Nix through my dotfiles. [nix-darwin](https://github.com/nix-darwin/nix-darwin) kept my work laptop and my personal laptop identical, and the declarative approach took the guesswork out of keeping anything in sync. It became a godsend on the homelab, where it replaced lengthy, fragile Ansible scripts with everything declared, and rebuilding from scratch was never scary because the declaration was the truth. Git kept a permanent ledger of every change, and a broken nightly upgrade was a rollback.

So when it came time to run AI inference on my own hardware, extending that to the render pipeline was the natural move. I came in assuming the declaration would cover the whole workload, and it covered the code. The weights, the drivers and the sandbox I built in are where the guarantees stopped. The declared workload is `sd-cli` — the `stable-diffusion.cpp` build that renders the panels — and the devshell that builds it.

{{< mermaid >}}
flowchart LR
    subgraph store["/nix/store: hashed, pinned, rebuilt identically"]
        lock["flake.lock"] --> drv["sd-cli derivation, pinned by commit"]
        lock --> shell["devshell"]
    end
    subgraph outside["Outside the store: no guarantee follows"]
        weights["model weights, GGUF on a data volume"]
        driver["libcuda.so from the host driver"]
        k8s["Kubernetes deployment"]
    end
    drv -. runs on .-> driver
    drv -. loads .-> weights
    shell -. builds against .-> driver
    drv -. ships into .-> k8s
{{< /mermaid >}}

Everything on the left rebuilds from git alone. Everything on the right can change under me while every hash on the left stays the same, and each section below is one of those arrows going wrong.

## The 15-second render that took 1,600 seconds

One night a render that normally takes about 15 seconds took 1,600 of them, exited 0, and produced a correct image, which is exactly how a slow night looks until you notice the number.

The binary links against CUDA, and Nix's sandbox doesn't expose the host's driver by default. `ldd` told the story:

```bash
$ ldd ./sd-cli | grep -i libcuda
libcuda.so.1 => /nix/store/…-cudatoolkit/lib/stubs/libcuda.so
```

That is the stub library, a compile-time shim with no implementation. The binary had silently linked against the stub library and been running on CPU the whole time. The fix is pointing the runtime at the real driver, as the [NixOS CUDA wiki page](https://wiki.nixos.org/wiki/CUDA) describes, and verifying the resolution changed:

```bash
export LD_LIBRARY_PATH=/run/opengl-driver/lib:$LD_LIBRARY_PATH
ldd ./sd-cli | grep -i libcuda
# libcuda.so.1 => /run/opengl-driver/lib/libcuda.so.1
```

I caught this one the same way I caught everything else that month, by auditing rendered panels against what I expected and then tracing the error through the logs. The fix went into the service definition.

## The weights that wouldn't pin

The store pins code beautifully, but model weights are not in the store. They are gigabytes on a data volume, and none of Nix's guarantees follow them. A model repository can update in place, and when it does, every hash in the configuration stays identical while the behavior changes anyway.

The flag was the part that fooled me. I passed `--steps 8` to cut render time, and every render kept taking exactly as long as it always had. The step count in the saved inference payload never moved, because a model-specific sigma preset — the per-step noise schedule the sampler denoises through — overrides the flag silently. And a build flag saying "CUDA" described the compilation rather than the artifact, so the check that mattered was looking at the machine code and confirming the GPU architecture was actually in the binary.

So I started pinning the engine by exact commit, treating the weights as untrusted mutable data, and trusting only what I could verify in the artifact itself.

Pinning by commit turned out to be necessary. [nixpkgs packages stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) at a master snapshot, and that snapshot's MiniMax-H3 version detector demands an `audio_patch_proj` tensor that the image-pruned GGUF this pipeline renders with does not carry, so the packaged build refuses the weights with "get sd version from file failed" before drawing anything. The packaged engine was cut from a source tree newer than my weights. Here is the pin, verbatim from the flake:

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

`backendStdenv` is the compiler environment from `cudaPackages` that already knows where the CUDA toolkit lives, and `CMAKE_CUDA_ARCHITECTURES=75` targets the TITANs in the cluster. The rest of `cmakeFlags` mirrors the CMakeCache of the prototype build the panels were validated against, as the comment says. The submodule pins ride along the same way, with ggml and CUTLASS fetched at the exact commits the validated checkout records and placed over the empty submodule directories in `postUnpack`.

## The garbage collector

The store has a hard boundary, and the first time I found it a hand-built binary that had worked for days failed with "cannot execute: required file not found". Its interpreter pointed at a glibc the [garbage collector](https://nix.dev/manual/nix/latest/store/) had removed when the system moved to a newer one, and since the binary was built inside a transient environment nothing had [rooted](https://nix.dev/reference/glossary/) its dependencies. Anything built outside a proper derivation loses its dependencies when the collector runs, long after the build.

The same boundary showed up one level up, where the render engine ships into Kubernetes. My first design threaded store paths through the deployment render, which works, and which forced three separate mechanisms just to keep one store path alive across garbage collection, a hand-maintained pin, a CI job to detect its drift, and a manual GC root. Needing three mechanisms to keep one path alive should have told me something. The cleaner shape is to build the toolchain into an OCI image in the flake and reference it by digest like every other image, which is where the deployment is heading.

## The devshell

Separately, and much smaller, building a CUDA binary inside Nix cost me an afternoon of small surprises, all of them caused by the isolation and none of them Nix's bug. The first is the unfree wall. CUDA packages are marked unfree, and `nixpkgs.config.allowUnfree` does not flow into a standalone `nix develop`, because devshells bypass the module system:

```nix
# Evaluates fine inside a NixOS config, fails the unfree check under the flake CLI:
pkgs.mkShell { packages = [ pkgs.cudaPackages.cuda_cudart ]; }
```

The flake CLI needs `--impure` where the `nix-shell` config file does not, and `--impure` drops the lock's guarantees, which is the opposite of why I use Nix. The rest of the afternoon went on smaller things. A shell entered on bare store paths runs no setup hooks, so `cmake` found no compiler. The merged toolkit attribute turned out to be the one that provides BLAS, not the attribute named after the library. And NixOS has no `/bin/bash`, so a script with that shebang fails from a service context because the interpreter is missing. I found each of those within the hour once I knew to expect them.

## Final Thoughts

What I actually got for it, after months:

* every binary and environment rebuilds identically
* one language describes the fleet and the pipeline
* the serving host rolls back instantly
* devshells are cheap enough to specialize per test suite
* agents can read my stack, since `nix run` hands an agent one-off commands without installing anything into an OS that then needs maintaining, and the declaration is context it can read

What it didn't buy is the weights, which still move outside the store's guarantees, or the drivers, which still mismatch silently, so I still verify artifacts by hand. What Nix changes is where the boundary sits. Inside the store, rebuilds stop being interesting, and every bug I actually had was past that line.

The one thing I still want is the weights, pinned and installed with the same guarantees the store gives code, and until Nix can do that I'd take the trade anyway. If you run models on plain Linux and have never tried [Nix](https://nix.dev/), this is the workload I would point you at.
