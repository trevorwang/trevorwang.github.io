---
title: "Letting an AI Drive My Mouse: How Many Gates Does It Take?"
date: 2026-12-15T20:27:55+08:00
draft: false
categories: ["WeChat"]
tags: ["AI Agent", "DeepSeek", "Computer Use"]
summary: "dsh 0.3.0-rc.2 turns automated computer control into a plugin toggle. Between flipping that toggle and getting CUA to actually click the calculator, there were four gates: the switch, system permissions, per-app consent, and a locked screen. In the end-to-end run, CUA computed 7 × 8 = 56."
cover:
    image: "/images/dsh-cua/cover.png"
    alt: "Letting an AI Drive My Mouse: How Many Gates Does It Take?"
    relative: false
---

On December 14, DeepSeek's WeChat account published the release notes for V4.1-Flash-1214. Only one sentence mentioned their own client: automated computer operation (CUA) is also available in DeepSeek Harness, **but you need to upgrade to 0.3.0-rc2**.

rc.2 shipped the same day. After upgrading and opening the plugins page, the first thing that jumps out is not a model capability — it is a permissions list.

![Four gates between the toggle and the mouse, all cleared](/images/dsh-cua/fig1.png)

## What the official release changed

V4.1-Flash-1214 was trained jointly on NVIDIA GPUs and Ascend 950DT; the web client, the app, and the API all switch to the new model at once, with no change to how the API is called. The announcement says the new version is a Pareto improvement on performance versus latency, thanks to parallel tool calls — total output length stays about the same while the number of times the model waits for tool results, and the time spent waiting, go down. The benchmarks are DeepSWE v1.1 and Terminal-Bench 4.1, covering both coding and long-horizon tasks.

CUA is the capability this release emphasizes. The instructions are blunt: grant permissions, give an instruction, and the model uses the computer in the background, reads the screen, and finishes the job for you. There are four demos: browsing e-commerce inside Codex per a request, comparing reviews, asking customer service, and adding to cart; screening job listings against a resume in DSH, signing up, and filling forms; modeling an interior photo in Blender and then making a poster in PS; changing a PPT theme and adding per-slide animations in DSH.

Four frameworks are listed as supporting this: DeepSeek Harness (that 0.3.0-rc2 line), Codex, Claude Code, and OpenCode. The backend can also be swapped — DSH CUA, Trycua, and Codex CUA are all adapted, and the configuration is in the "Automated Computer Operation" section of the official API docs.

## rc.2 itself changed almost exactly one thing

The release notes are short. One addition: automated computer operation can be enabled from "Built-in plugin settings" on the plugins page. Three fixes, two of which hinge on signing — **"sign the Computer Use helper distributed via NPM"**; another for a startup failure caused by the deprecated `agents` config in old profiles; and one for the expand behavior of the session panel.

Plus one more template: cua-mcp, launched directly with `dsh --profile cua-mcp`.

So this release exists to clear the road for CUA. Put the switch in the UI, sign the helper binary, and hand over a separate MCP entry point for standalone use.

## The switch hides in the plugins page's built-in settings

Scroll down the plugins page and there is a new row in the Built-in plugin settings area. The description is one sentence: "Allow the agent to directly control applications on your computer."

The toggle is off. Turn it on and a dialog pops up, its title already blocking the way:

> Set up computer use before use
> Computer use is enabled and requires Accessibility and Screen Recording permissions to run. Open the plugin details to finish setup.

Two buttons only: Later and Open settings. Open settings takes you to the details page.

![The prompt after flipping the switch](/images/dsh-cua/cua-on.png)

## After the switch, permissions come first

The details page says it outright: Computer use requires the following system permissions to run. Two items, each with a Request permission button.

Accessibility lets DSH Computer Use.app read UI content, click, and type. Screen Recording lets it capture the window of a selected app.

The first time you click Request permission on the Accessibility row, the button does not turn into "granted" — instead macOS System Settings comes up. The grant has to be ticked by hand in System Settings; CUA cannot click Agree on your behalf. After ticking both and coming back to click Request permission on Screen Recording once more, both rows on the details page finally read Allowed.

![Both system permissions now read Allowed](/images/dsh-cua/cua-perms-allowed.png)

Further down is a Preferences block. One toggle, labeled "Allow requests to use the system mouse and keyboard," with a line of fine print that makes the deal clear up front: it lets the agent request mouse and keyboard control within a session, and **each session still needs one human approval**. That toggle is still off.

At the bottom, Saved application permissions, with one line: "No saved application permissions." Nothing stored yet.

## With permissions in place, it stalls at "consent"

![cua-mcp reporting its capabilities, and one consent error](/images/dsh-cua/fig2.png)

The cua-mcp template in rc.2 is light: one bundle, 220 KB, no web UI dependency. Once `dsh --profile cua-mcp` starts, it is a stdio MCP server whose serverInfo is `dsh_cua 0.3.0-rc.2`, exposing just 3 tools:

```
cua_get_api_reference   # call this first for the full cua API reference (the docs say you will guess the API wrong otherwise)
cua_run_code            # run code in a persistent TypeScript environment
cua_reset               # clear this connection's runtime environment
```

In `cua_run_code` I first ran `await cua.getCapabilities()`, and this is what it reports about itself:

```
accessibility: true      screenRecording: true     sessionLocked: false
systemInput: false       keyboard: ["app"]         browser: false
methods: 25
```

Both permission rows are true now. But `await cua.getApp('com.apple.calculator')` still throws:

```
The connected MCP client does not support elicitation, so nobody can grant this request;
start the server with DSH_CUA_CONSENT=allow to grant application and pointer access without a human
```

The system permissions belong to the DSH Computer Use.app binary; per-app authorization goes through MCP elicitation, where the client pops up a dialog to ask a human. The stdio probe I used for testing does not answer elicitation, so "nobody can approve it." The error hands you the way out: the environment variable `DSH_CUA_CONSENT=allow`. With that set, getApp goes through.

One more detail: `systemInput: false` and `keyboard: ["app"]` mean it has no system-level pointer control, and keyboard input only goes in at the app level.

A quick look at the app list: 8 apps were running at the time — Chrome, Notes, Finder, Tailscale, Ghostty, Clash Verge, System Settings, plus Calculator, which CUA itself had launched.

## End to end: open the calculator, click 7 × 8, get 56

![CUA end to end: calculator, 7 × 8 = 56](/images/dsh-cua/fig3.png)

I used the calculator for one model-independent mechanical exercise. Four steps:

1. `cua.getApp('com.apple.calculator')` — an app that is not running gets launched implicitly; the window is 230×408, at (510, 495).
2. `app.getAccessibilityTree(windowId)` — 25 AXButton nodes come back, of which `7` is `[6]`, `Multiply` is `[9]`, `8` is `[7]`, and `Equals` is `[21]`.
3. `app.invoke(id)` four times — all four returned `dispatched: true`.
4. Read the tree again: `AXStaticText "Edit field" = "56"`, `"Last Expression" = "7 × 8"`. `win.getScreenshot()` returned a 230×408 PNG, the one on the left.

No `activate()` anywhere, no real mouse movement; it all went through AX invoke, done in the background without stealing window focus. The keyboard-and-mouse authorization in Preferences stayed off the whole time, and it did not block this run.

One small trap you will hit: when Finder has no windows open, calling `getAccessibilityTree()` on `com.apple.finder` directly reports `NATIVE_ERROR: Accessibility resolve window ID failed with error -25201`; Calculator and Chrome, which had windows, worked fine.

## Boundaries

The model side is untested: there is no usable DeepSeek account on this machine to run V4.1-Flash-1214 on long-horizon tasks, and none of the four official demos (shopping, job applications, Blender modeling, editing a PPT) were reproduced.

What this round verified is CUA's mechanical capability — reading the tree, invoking, screenshots, implicitly launching apps. Whether the model itself knows which thing to click is a different question, and that has to wait until a model is wired up.

Earlier I also hit `SESSION_LOCKED: macOS is locked` once — the machine was locked at the time. Only after unlocking did the runs above work.

## What these four gates tell you

The official copy describes CUA as two steps: grant permissions, give an instruction. In practice it is: a plugin switch, two system permissions (ticked by hand in System Settings), an optional keyboard-and-mouse authorization, and an unlocked screen; on the program side there is still MCP's elicit consent, or manually setting `DSH_CUA_CONSENT=allow`.

What really decides whether CUA is usable is not how smart the model is, but whether anyone is willing to click through those gates manually. If you want to try it on your own machine, think it through first: are you willing to hand a binary Accessibility and Screen Recording?
