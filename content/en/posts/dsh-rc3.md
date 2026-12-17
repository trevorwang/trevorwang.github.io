---
title: "dsh rc.3: Computer Use Is On by Default — and It Stops to Ask"
date: 2026-12-17T08:32:50+08:00
draft: false
categories: ["WeChat"]
tags: ["AI Agent", "dsh", "Computer Use", "DeepSeek"]
summary: "dsh 0.3.0-rc.3 flips the CUA plugin on by default: same profile, rc.2 shows the switch off and rc.3 on. A real model run of 123 × 45 stopped twice to ask — lock screen, then a timed-out app approval — and finished in 15 steps / 352K tokens with 5,535. The preview pointer never showed up."
cover:
    image: "/images/dsh-rc3/cover.png"
    alt: "dsh rc.3: Computer Use is on by default"
    relative: false
---

In 0.3.0-rc.2, Computer Use (CUA) was still tucked behind a switch on the plugins page: find it, flip it, then walk through the permission prompts. The first line of the rc.3 release notes says the CUA plugin is now enabled by default; another says the app-cast preview was improved and a virtual pointer now appears in the interface.

So what does a model with mouse access actually do once it's on by default? On the same Mac I copied the local profile twice, ran rc.2 in one and rc.3 in the other, and gave a real model one small job: open Calculator and compute 123 × 45.

## The switch is one default value apart

![Same profile, two defaults](/images/dsh-rc3/fig1.png)

On rc.2's plugins page the Computer use toggle is grey; on rc.3 the same row is black. Both profiles were copied from the same source and I never touched the switch.

It's the same line of code: `dsh-cua/lib/index.js`, line 3789 in rc.2 reads `enabled: Schema.boolean().default(false)`, and line 3903 in rc.3 reads `default(true)`. The plugin list and patch layers are identical between the two versions. The system permissions didn't change either: Accessibility and Screen Recording both say Allowed, because the signed grant belongs to the same DSH Computer Use.app, so a version bump doesn't ask you to re-tick anything.

## It got blocked twice

The instruction was blunt: "Use the computer-use tool to open macOS Calculator, type 123 × 45, and read the result back. Don't compute it any other way." The model was DeepSeek-V4.1-Flash, with the plugin on and the Computer use status visible in the top-right corner of the chat.

![On by default, it asked twice first](/images/dsh-rc3/fig2.png)

The first wall was the lock screen. The model loaded the computer-use skill as instructed, then made two CUA calls: read capabilities, list apps. What came back was `sessionLocked: true`. In its Think block it noted that the skill requires stopping and asking the user to unlock when sessionLocked is true, and raised a picker: "Unlocked, continue / Cancel task." It didn't try to click anything on its own.

After I unlocked and clicked "Unlocked, continue," it re-read capabilities and called `cua.getApp('com.apple.calculator')` to bring Calculator up — and hit the second wall: the app-level authorization prompt. That prompt has to be clicked by a human in the UI; nobody did, and it timed out. The model stopped again and raised a second picker: "Allowed, continue / Use another method / Cancel task," with a note in Think not to retry on its own.

Only after clicking "Allowed, continue" did it actually move. It noticed Calculator still held the previous 7 × 8 = 56 from an earlier run and cleared it, walked the accessibility tree for buttons, pressed 123 × 45 =, read back 5,535, and attached a screenshot of the window it had taken itself.

From unlock to answer took about two minutes: 15 steps, 352K tokens, 92% cache hit. Total elapsed was 44 minutes 37 seconds, of which 42 minutes were spent waiting for a human to answer.

## What default-on actually means

The switch hasn't moved; you just don't have to go look for it. The real change: once installed, the plugins page already has an agent holding the `cua_run_code` tool, so the very first conversation can drive the mouse without touching config again.

Three gates remain: system permissions, app-level authorization, and the lock-screen check. If nobody nods at any one of them, it stays put.

rc.3 also patches a leak in chat mode: in rc.2, with plugins enabled, the Chat preset would drag in tools that weren't its own. Diffing dump-config across versions, rc.3's preset-chat adds a `tool-registry-native` entry whose allowlist is only `web_search` and `web_fetch`. Chat mode still ships without CUA tools.

## The pointer I never saw

![The cast preview never started](/images/dsh-rc3/fig3.png)

The evidence I most wanted from this release was the virtual pointer: movement path, click position. I didn't get it.

The blocker is at the OS layer. In the desktop screenshot, macOS has raised a dialog: "DSH Computer Use is requesting to bypass the system private window picker and directly access your screen and audio" — and nobody ever clicked Allow.

The cast preview only starts once that dialog is allowed, so the panel never appeared, and the `cua-pointer` overlay registered to `app-cast.overlay` in the UI never got a chance to draw.

One more detail: the npm build of `dsh-cua-animations` ships source only, no animator binary — that gets compiled only when the Desktop app is packaged. The OS-level border and pointer were never part of the web build.

## Scorecard

![Six changes, three with evidence](/images/dsh-rc3/fig4.png)

Three of the six changes have local evidence: the default switch, the guidance prompts, and the chat-mode allowlist. The cast preview and virtual pointer were not reproduced — stuck behind a system dialog that needs a human click. The macOS screenshot fix and the two Windows items are outside what this machine can verify.

What's worth remembering isn't the switch itself, but that in both pauses the model stopped as instructed: no clicking while locked, no retrying after an authorization timeout. For an agent that can drive your desktop, knowing when not to move matters more than knowing how.

Would you rather CUA be on or off by default?
