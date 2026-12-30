---
title: "A Persistent Agent Session Server on a Pi"
description: "The nightly render used to be a laptop I babysat, morning and night. Now my agent sessions live on a Pi behind Rex, reachable from my phone in one tab. What that unlocked, the module that stands it up, and the deploy failures worth telling."
date: 2026-12-10
tags: ["engineering", "nixos", "homelab", "tailscale", "raspberry-pi", "deploy-rs"]
---

For the first weeks of Forecats, the nightly render was a laptop propped open somewhere in the house. I ran to it first thing in the morning to read the logs and type out whatever commands the night needed, then did the same at night once the house went quiet. I was worried about failures and permission gates the entire time, and any idle hour felt like wasted time: the render was a Christmas gift, and I was babysitting it.

Moving the work to a box that is always on and reachable from my phone ended that. Sessions, files and task state live on the box; my phone and my Mac are both just doors into it. And every piece of it, from the login server to the firewall rules, is declared in the same flake as the rest of my fleet, so the box is reproducible like everything else I run. The first time I checked a render from the train it was pure relief: I could glance at it, nudge it along whenever I had a free moment, and stop being tied to a computer. This post is about the session layer that made the relief real, what it costs to stand up, and where it is headed.

## The shape

Three parts:

1. **A small always-on host that isn't my workstation.** A Raspberry Pi 4 with 8 GB. Cheap, silent, low-power, always running.
2. **Rex as the session layer.** Rex is an agent-session server (Superlogical); its NixOS module gives me a login server that my devices connect to and resume work through.
3. **Tailscale for reachability.** The login server is published over Tailscale Serve, so the endpoint is HTTPS and reachable from anywhere, with identity handled by the tailnet: my phone and my Mac both arrive as me, via GitHub login.

The Pi runs a full NixOS config managed the same way as the rest of my fleet: one flake, deployed with deploy-rs, no hand-edited state. The whole thing is one role module with slices, and the interesting part is how little the interesting bits weigh:

```nix
# flake module excerpt: nix/system/devbox.nix
(lib.mkIf cfg.rex.enable {
  services.rex.loginServer = {
    enable = true;
    # The first `rex` connect starts the server; an idle devbox runs
    # no root process.
    socketActivation = true;
    tailscaleServe.enable = true;
    accounts.${cfg.rex.account}.principals = [ cfg.rex.principal ];
  };
})
```

Socket activation matters more than it looks: an idle devbox runs no root process, and the first connect starts the server. The `rex`, `tailscale` and `humanSetup` slices all default to a single `struble.devbox.enable` flag, so the role alone is the whole devbox, and a fleet host that wants one slice takes that slice's own option. The principal is a tailnet identity (`tailscale:mattstruble@github`), which is why there is no password anywhere in this setup.

It's worth being honest about what this doesn't replace. Long architecture sessions still happen at the desk with a full keyboard and two monitors. What the dev box buys is the dead zone between sessions: reviewing a diff, unblocking a task, checking whether last night's pipeline ran. That in-between work used to be lost time. Now it isn't.

## Why not just SSH

Anyone can ssh into a Pi from a phone, and that shape is its own tax: the terminal app, the keys, the background process that dies when the phone locks. Rex gives all of that for free. The ssh is built in, the sessions stay alive on the box, and the interface keeps multiple tabs and panes open that hold your spot between devices. The Pi window on my phone and the Pi window on my Mac are the same window; the long runs are the same runs; checking on the nightly means going to the same tab instead of fiddling with ssh and background processes. When a session matters, it should not depend on the device holding it.

## The proof is boring days

The test of a setup like this is the days nothing goes wrong. Last week I reviewed a failed deploy's log lines on the train, flipped a config value, redeployed, and confirmed it from the platform. Total elapsed time: one commute segment. That evening I picked up the same session on the Mac and the context was intact.

The page you're reading is part of the proof: this website, the Forecats deep dives, and the research behind its [project page](/projects/forecats/) all live on the dev box itself. Some of it was written at the desk, some from the train, and nothing had to be anywhere else first.

## What standing it up cost

Four failed deploys got it running, and two are worth telling.

deploy-rs makes three passwordless sudo calls on the target, not one: the activation, a wait step, and a final cleanup that removes a canary file whose name ends in a 32-character hash. I scope sudo tightly on every host, and my first sudoers rule covered the activation but not the cleanup, so deploys rolled back at the confirmation step and looked like a rollback bug. The wildcard fix was the fun part: a `*` in a sudoers rule for an `rm` command is an arbitrary-file-delete primitive, but the hash is always exactly 32 characters, and sudoers `?` matches exactly one character. Thirty-two question marks match the canary and nothing else.

The second failure was a Pi with no RTC. The firmware starts the clock at the image's build timestamp until NTP syncs, so the first boot ran about 35 days in the past, and failures in that window are pre-journald and invisible: the root-partition expansion and the home-manager activation both failed silently on a healthy image. First-boot bugs on a headless board are invisible bugs, so the mitigations live in the image itself: the root filesystem is pre-sized at build time, and the dev box's working directories are baked in, because the home configuration references them and its first activation hard-fails on a dangling path.

(The other two: overriding `security.sudo.extraRules` silently deleted nixpkgs' own root and wheel grants along with mine, which is why the fleet's sudo rule is now a named option hosts empty rather than override; and cross-compiling aarch64 through emulation on my faster host measured 5-20x slower than letting the Pi build natively, so the Pi builds its own closures through deploy-rs' remoteBuild path.)

## Where this is headed

The dev box is slice one. The direction is agents that run on the cluster itself, not on a box I log into: each agent session in its own gVisor sandbox pod, no direct egress, no credentials inside, reaching capabilities only through scoped proxies. The point of all that isolation is a simpler promise: agents I do not have to babysit. They run behind Rex, the same simple interface I use today, with the safety and the failure contained outside the pod instead of in my worry. Nothing ships until the sandbox runtime and the output check pass the human gates first, but the shape of the destination is already decided, and the Pi in front of me is the first floor of it.
