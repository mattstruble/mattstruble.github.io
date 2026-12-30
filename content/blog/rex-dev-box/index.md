---
title: "A Persistent Agent Session Server on a Pi"
description: "The nightly render used to be a laptop I babysat, morning and night. Now my agent sessions live on a Pi behind Rex, reachable from my phone in one tab. What that unlocked, the module that stands it up, and the deploy failures worth telling."
date: 2026-12-10
tags: ["engineering", "nixos", "homelab", "tailscale", "raspberry-pi", "deploy-rs"]
---

For the first weeks of Forecats, the nightly render was a laptop propped open somewhere in the house. I ran to it first thing in the morning to read the logs and type out whatever commands the night needed, then did the same at night once the house went quiet. I was worried about failures and permission gates the entire time, and any idle hour felt like wasted time: the render was a Christmas gift, and I was babysitting it.

Moving the work to a box that is always on and reachable from my phone ended that. Sessions, files and task state live on the box, and either device lands me in the same session. And every piece of it, from the login server to the firewall rules, is declared in the same flake as the rest of my fleet, so the box is reproducible like everything else I run. The first time I checked a render from the train it was pure relief: I could glance at it, nudge it along whenever I had a free moment, and stop being tied to a computer.

## The shape

Three parts:

1. **A small always-on host that isn't my workstation.** A Raspberry Pi 4 with 8 GB. Cheap, silent, low-power, always running.
2. **Rex as the session layer.** Rex is an agent-session server (Superlogical); its NixOS module gives me a login server that my devices connect to and resume work through.
3. **Tailscale for reachability.** The login server is published over Tailscale Serve, so the endpoint is HTTPS and reachable from anywhere, with identity handled by the tailnet: my phone and my Mac both arrive as me, via GitHub login.

The Pi runs a full NixOS config managed the same way as the rest of my fleet: one flake, deployed with deploy-rs, no hand-edited state. The whole thing hangs off one role module with slices:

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

With socket activation the box sits idle with nothing running as root until I connect. The `rex`, `tailscale` and `humanSetup` slices all default to a single `struble.devbox.enable` flag, so the role alone is the whole devbox, and a fleet host that wants one slice takes that slice's own option. The principal is a tailnet identity (`tailscale:mattstruble@github`), which is why there is no password anywhere in this setup.

Long architecture sessions still happen at the desk with a full keyboard and two monitors. What the dev box buys is the dead zone between sessions: reviewing a diff, unblocking a task, checking whether last night's pipeline ran, which used to be dead time I couldn't use.

## Why not just SSH

Anyone can ssh into a Pi from a phone, and that shape is its own tax, the terminal app, the keys, the background process that dies when the phone locks. Rex gives all of that for free. The ssh is built in, the sessions stay alive on the box, and the interface keeps multiple tabs and panes open that hold your spot between devices. When I open the Mac in the evening the session is sitting exactly where the phone left it, and checking on the nightly means going to the same tab instead of fiddling with ssh and background processes.

## Boring days

Last week I reviewed a failed deploy's log lines on the train, flipped a config value, redeployed, and confirmed it from the platform. The whole thing took one train ride. That evening I picked up the same session on the Mac and the context was intact.

The site itself runs on the box: this website, the Forecats deep dives, and the research behind its [project page](/projects/forecats/) all live there. Some of it was written at the desk, some from the train, and nothing had to be anywhere else first.

## What standing it up cost

Four failed deploys got it running, and three are worth telling.

### The canary with 32 question marks

deploy-rs makes three passwordless sudo calls on the target, not one: the activation, a wait step, and a final cleanup that removes a canary file whose name ends in a 32-character hash. I scope sudo tightly on every host, and my first sudoers rule covered the activation but not the cleanup, so deploys rolled back at the confirmation step and looked like a rollback bug. The wildcard fix was the fun part: a `*` in a sudoers rule for an `rm` command is an arbitrary-file-delete primitive, but the hash is always exactly 32 characters, and sudoers `?` matches exactly one character. Thirty-two question marks match the canary and nothing else.

The sudoers rule bit twice. The first bite was overriding `security.sudo.extraRules` to keep the list clean, which silently deleted nixpkgs' own root and wheel grants along with mine, and the host became reachable only through whatever wildcard remained. That is exactly as terrifying as it sounds, and it is why the fleet's sudo rule is now a named option that hosts empty rather than override.

### The clock that booted 35 days in the past

The Pi has no RTC. The firmware starts the clock at the image's build timestamp until NTP syncs, so the first boot ran about 35 days in the past, and failures in that window are pre-journald and invisible: the root-partition expansion and the home-manager activation both failed silently on a healthy image. I couldn't see first-boot failures on a headless board until NTP synced, so the mitigations live in the image itself: the root filesystem is pre-sized at build time, and the dev box's working directories are baked in, because the home configuration references them and its first activation hard-fails on a dangling path.

(And cross-compiling aarch64 through emulation on my faster host measured 5-20x slower than letting the Pi build natively, so the Pi builds its own closures through deploy-rs' remoteBuild path.)

## Where this is headed

The dev box is slice one. The direction is agents that run on the cluster itself, not on a box I log into: each agent session in its own gVisor sandbox pod, no direct egress, no credentials inside, reaching capabilities only through scoped proxies. The point of all that isolation is agents I do not have to babysit. They run behind Rex, the same simple interface I use today, with the safety and the failure contained outside the pod instead of in my worry. Nothing ships until the sandbox runtime and the output check pass the human gates first. The Pi in front of me is step one, and it's running tonight's render.
