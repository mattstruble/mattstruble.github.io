---
title: "A Dev Box for the Commute: Standing Up Rex on a Raspberry Pi"
description: "I wanted to work on my homelab during my commute and from the couch, without being glued to a desk. Here's the Pi-based dev box that made that real, and the four deploy failures it took to get there."
date: 2026-12-10
tags: ["engineering", "nixos", "homelab", "tailscale", "raspberry-pi", "deploy-rs"]
---

# A Dev Box for the Commute: Standing Up Rex on a Raspberry Pi

Most of my homelab work happens in long, focused sessions at a desk: a terminal, an editor tuned exactly the way I like it, and a couple of hours of uninterrupted attention. The problem is that those sessions don't match when I actually have time. The best window I get most days is a commute, and the device I have then is a phone.

So the goal was simple to state: I want to pick up any of my homelab projects, mid-thought, from the train, and put it back down at home without anything being stranded on one machine. No "I'll finish that when I'm at my desk." No syncing grievances. One environment, reachable from everywhere I actually am.

## The shape of the solution

The answer has three parts:

1. **A small always-on host that isn't my workstation.** A Raspberry Pi 4 with 8 GB. Cheap, silent, low-power, and always running.
2. **Rex as the session layer.** Rex is an agent-session server; its NixOS module gives me a login server that my devices connect to and resume work through. Sessions, files and task state live on the box, not on any client.
3. **Tailscale for reachability.** The login server is published over Tailscale Serve, so the endpoint is HTTPS, encrypted, and reachable from anywhere, with identity handled by the tailnet: my phone and my Mac both arrive as me, via GitHub login.

```mermaid
flowchart LR
    P[iPhone, on the train] -->|Tailscale| T[Tailscale Serve]
    M[Mac, at home] -->|Tailscale| T
    T --> R[Rex login server]
    R --> S[(Pi 4 dev box: sessions, notes, task state)]
    S --> C[Local LLM gateway, for agent sessions]
```

The Pi runs a full NixOS config managed the same way as the rest of my fleet: one flake, deployed with deploy-rs, no hand-edited state. Anything I can do from the desk, I can do from the phone over the same session. When I sit down at the Mac later, the work is already there, exactly where I left it.

It's worth being honest about what this doesn't replace. Long architecture sessions still happen at the desk with a full keyboard and two monitors. What the dev box buys is the elimination of the dead zone between sessions: reviewing a diff, unblocking a task, checking whether last night's pipeline ran, writing the note that would otherwise evaporate before I got home. That in-between work used to be lost time. Now it isn't.

## The deploy war stories

Of course, standing it up took four failed deploys, and each one taught something that applies well beyond this box.

### deploy-rs makes three sudo calls, not one

I scope sudo tightly on every host, which broke deploys in a way that looked like a rollback bug. deploy-rs actually makes three passwordless sudo calls on the target: the activation itself, a wait step, and a final cleanup that removes a canary file whose name ends in a 32-character hash. If your sudoers rule doesn't cover all three, the deploy rolls back at the confirmation step.

The canary cleanup was the fun one. A `*` wildcard in a sudoers rule for an `rm` command is an arbitrary-file-delete primitive, so I didn't want that. But the hash is always exactly 32 characters, and sudoers `?` matches exactly one character. Thirty-two question marks match the canary and nothing else.

### nixpkgs puts its own sudo defaults inside extraRules

This one bit hardest. My first attempt overrode the sudo rules list to keep it clean, which silently deleted nixpkgs' own root and wheel entries along with my additions. The host became reachable only through whatever wildcard remained, which is exactly as terrifying as it sounds.

The fix was structural: the fleet's passwordless grant became a named option that each host can empty or extend, so nobody ever again overrides the base list by accident. When a default is dangerous to override, don't document the danger; make an option that carries the override safely.

### A Pi without an RTC boots 35 days in the past

The Pi has no battery-backed clock, so the firmware starts the clock at the image's build timestamp until NTP syncs. First boot ran about 35 days in the past, and failures in that window are pre-journald and invisible: the root-partition expansion and the home-manager activation both failed silently on a healthy image.

Two mitigations went into the image itself. The root filesystem is pre-sized at build time, so a card survives even if expansion never runs. And the dev box's working directories are baked into the image, because the home configuration references them and its first activation hard-fails on a dangling path. First-boot determinism matters more on a headless board than any amount of post-boot cleverness.

### Cross-compiling was 20x slower than just letting the Pi build

I assumed building aarch64 closures on my faster x86 host through emulation would be a win. It measured 5-20x slower than letting the Pi compile natively. deploy-rs builds on the target by default, and that default is correct here. Measure before optimizing; the "slow" small board was the fast path.

## The payoff

The test of a setup like this is boring days. Last week I reviewed a failed deploy's log lines on the train, flipped a config value, redeployed, and confirmed it from the platform. Total elapsed time: one commute segment. At home that evening I picked up the same session on the Mac and the context was intact, because there was only ever one context.

None of the individual pieces are exotic: a Pi, NixOS, deploy-rs, Tailscale, and a session server. What makes it work is that every piece was chosen to keep *state in one place* and make everything else stateless clients. The dev box doesn't sync with my devices. My devices attach to it.

The proof is the page you're reading: this website, the Forecats project's notes, and the research behind its [project page](/projects/forecats/) all live on the dev box itself. Some of it was written at the desk, and some of it was written from the train, and nothing had to be anywhere else first.
