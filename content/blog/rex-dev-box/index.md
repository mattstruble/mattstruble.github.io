---
title: "A Persistent Agent Session Server on a Pi"
description: "The agent sessions I used to babysit on a propped-open laptop, morning and night, now live on a Pi behind Rex that I can reach from my phone. How I set it up with NixOS, Tailscale and deploy-rs, and what four failed deploys taught me."
date: 2026-12-10
tags: ["engineering", "nixos", "homelab", "tailscale", "raspberry-pi", "deploy-rs"]
---

For the first weeks of [Forecats](/projects/forecats/) the agent sessions that ran the nightly render lived on a laptop propped open somewhere in the house. I ran to it first thing in the morning to read the logs and type out whatever commands the night needed, then did the same at night once the house went quiet. I was worried about failures and permission gates the entire time, and any idle hour felt like wasted time, since the render was a Christmas gift and I was babysitting it.

Moving those sessions to a box that is always on and reachable from my phone ended that. The sessions, files and task state live on the box, and either device drops me into the same one. Every piece of it, from the login server to the firewall rules, is declared in the same flake as the rest of my fleet, so the box is reproducible like everything else I run. The first time I checked on a render from the train it was pure relief, because I could glance at it, nudge it along whenever I had a free moment, and stop being tied to a computer.

## The Goal

I had three goals for the box:

1. A small always-on host that isn't my workstation, which turned out to be a Raspberry Pi 4 with 8 GB because it is cheap, silent and low power.
2. [Rex](https://superlogical.com/rex) as the session layer. Rex is an agent-session server, and its NixOS module gives me a login server that my devices connect to and resume work through.
3. [Tailscale](https://tailscale.com/kb/1312/serve) for reachability. The login server is published over Tailscale Serve, so the endpoint is HTTPS and reachable from anywhere, and identity is handled by the tailnet, since my phone and my Mac both arrive as me via GitHub login.

The Pi runs a full NixOS config managed the same way as the rest of my fleet, with one flake deployed by [deploy-rs](https://github.com/serokell/deploy-rs) and no hand-edited state. The whole thing hangs off one role module:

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

`socketActivation` means the first `rex` connect starts the server, so the box sits idle with nothing running as root until I connect. `tailscaleServe` publishes that server over the tailnet as HTTPS, and `principals` names the one tailnet identity allowed in, `tailscale:mattstruble@github`, which is why there is no password anywhere in this setup. The `rex`, `tailscale` and `humanSetup` pieces all default to a single `struble.devbox.enable` flag, so turning on the role gives a host the whole devbox, and a fleet host that wants only one piece takes that piece's own option.

This is the path a connection takes, from either device:

{{< mermaid >}}
sequenceDiagram
    participant D as Phone or Mac
    participant T as Tailscale Serve
    participant R as rex login server
    participant S as Agent session on the Pi
    D->>T: rex connect, tailnet identity via GitHub
    T->>R: first connection starts the socket
    R->>S: resume the session where it was left
    S-->>D: same tabs and panes on both devices
    Note over D,S: The session never leaves the Pi, so a locked phone costs nothing
{{< /mermaid >}}

Long architecture sessions still happen at the desk with a full keyboard and two monitors. What the dev box buys is the dead time between sessions, when I can review a diff, unblock a task, or check whether last night's pipeline ran.

## Why not just SSH

Anyone can ssh into a Pi from a phone. The tax is the terminal app, the keys, and the background process that dies when the phone locks. Rex handles all of that. The ssh is built in, the sessions stay alive on the box, and the interface keeps multiple tabs and panes open that hold your spot between devices. When I open the Mac in the evening the session is sitting exactly where the phone left it, and checking on the nightly means going to the same tab instead of fiddling with ssh and background processes.

## Boring days

Last week I reviewed a failed deploy's log lines on the train, flipped a config value, redeployed, and confirmed it in the browser tab. The whole thing took one train ride. That evening I picked up the same session on the Mac and the context was intact.

The site itself runs on the box, including this post and the research behind the Forecats [project page](/projects/forecats/), and some of that was written at the desk and some from the train.

## What standing it up cost

Four failed deploys got it running, and two of them are worth telling.

### The canary with 32 question marks

deploy-rs makes three passwordless sudo calls on the target rather than one, which are the activation, a wait step, and a final cleanup that removes a canary file whose name ends in a 32-character hash. I scope sudo tightly on every host, and my first sudoers rule covered the activation but not the cleanup, so deploys rolled back at the confirmation step and looked like a rollback bug. The fix was a wildcard, and getting it right was the fun part. A `*` in a sudoers rule for an `rm` command is an arbitrary-file-delete primitive, but the hash is always exactly 32 characters and, as the [sudoers man page](https://www.sudo.ws/docs/man/sudoers.man/) explains, `?` matches exactly one character. Thirty-two question marks match the canary and nothing else.

The same rule bit me a second time. I had overridden `security.sudo.extraRules` to keep the list clean, which silently deleted nixpkgs' own root and wheel grants along with mine, and the host became reachable only through whatever wildcard remained. That is exactly as terrifying as it sounds, and it is why the fleet's sudo rule is now a named option that hosts leave empty rather than override.

### The clock that booted 35 days in the past

The Pi has no RTC, so the firmware starts the clock at the image's build timestamp and runs with it until NTP syncs. That put the first boot about 35 days in the past, and any failure in that window happens before journald and is invisible. The root-partition expansion and the home-manager activation both failed silently on a healthy image. Since I couldn't see first-boot failures on a headless board until NTP synced, I moved the mitigations into the image itself, pre-sizing the root filesystem at build time and baking in the dev box's working directories, because the home configuration references them and its first activation hard-fails on a dangling path.

One more thing I tried and dropped was cross-compiling. Building aarch64 through emulation on my faster host measured 5 to 20 times slower than letting the Pi build natively, so the Pi builds its own closures through deploy-rs' `remoteBuild`.

## What's Next

The dev box is the first step. The direction is agents that run on the cluster itself, with each agent session in its own gVisor sandbox pod that has no direct egress and no credentials inside and reaches capabilities only through scoped proxies. The point of all that isolation is agents I don't have to babysit, running behind Rex and the same simple interface I use today. Nothing ships until the sandbox runtime and the output check pass my own review first. For now the Pi on my desk is handling tonight's sessions.
