---
title: "KuGou Open-Sourced a HarmonyOS Migration Workbench. Can It Actually Migrate for You?"
date: 2026-12-08T08:18:19+08:00
draft: false
categories: ["WeChat"]
tags: ["鸿蒙", "HarmonyOS"]
summary: "KuGou's open-source HarmonyOS migration workbench claims roughly 80% less manual effort and about 95% fidelity. The two repos sit at 9 stars and 1 star; the shell is 60,000 lines of Next.js, the substance a 51-file Python CLI with 40 subcommands."
cover:
    image: "/images/harmony-wb/cover.png"
    alt: "KuGou open-sourced a HarmonyOS migration workbench. Can it migrate for you?"
    relative: false
---

On December 7, ITHome reported that KuGou had open-sourced a HarmonyOS porting workbench, and attached two figures to it: **about 80% less manual effort, and roughly 95% fidelity per requirement.**

Two repositories, created the same day, abandoned the same day. Stars: 9 and 1.

I got both halves running locally — the Python side all the way to an emitted receipt, the web side up to a page that renders. This post is not about what they announced. It is about **which part of the job it actually does for you**.

## First, separate the two things that were open-sourced

![Two repositories, one physical exam](/images/harmony-wb/fig1.png)

`harmony-ai-workbench` is the shell: Next.js 15 + React 19 + Ant Design 5, 483 ts/tsx files, sixty thousand lines, with pages for login, AI employees, knowledge base, a translation bench and an integration bench.

`android-to-harmony-harness` is the substance: Python 3.9–3.12, 51 files, eleven thousand lines, one CLI, 40 subcommands.

The workbench's own README is explicit: **source encoding, build and device acceptance for the translation bench are provided by the harness.**

In other words, the part that does the work is not the good-looking UI. It is the command-line orchestration living in the other repository.

![What the web side looks like running](/images/harmony-wb/shot-login.png)

## The Python side: three checks, all passing

The first hurdle was not Python, it was the Python version. This machine defaults to 3.15; the dependency lock accepts only 3.9–3.12 and refuses to start: "select that interpreter." I installed a 3.12 through uv, built a dedicated venv, and got in that way.

Once inside, all three steps went clean:

![bootstrap, capabilities, selftest](/images/harmony-wb/fig2.png)

`bootstrap` returned `dependencies_ready`; `capabilities` spat out the contract `migration-harness/1` and the 40 subcommands; `selftest` passed all 11 checks.

The two lines worth reading are in `capabilities`: visual comparison thresholds of `SSIM ≥ 0.85` and `MAE ≤ 0.12`, plus `huawei_provider: not_configured`.

The first pair means it turned "does it look the same" into a computable number. The second means it does not ship Huawei-side capability.

## Every self-test green, and it still refuses to certify you

One line in the selftest output made me read it twice:

```
"scope": "offline synthetic portability;
          no real DevEco build, browser, device, business acceptance"
"quality_gate_granted": false
```

In plain terms: this run proves the thing works in an offline synthetic environment. **No real DevEco build, no browser, no device, no business acceptance** — therefore no quality gate is granted.

That is not a well-written disclaimer. It is the design. The same posture shows up again when I run the offline demo.

## I ran the demo to the end. Verdict: demo_only

![The demo's verdict card](/images/harmony-wb/fig3.png)

Five acceptance points pass, zero failures, 0.58 seconds of execution — and the receipt status reads `demo_only`.

The same receipt carries three limits of its own, and the first one is brutal:

- Coverage applies only to the declared state inventory; whether the semantics are complete needs a human to look
- A local approval record needs a trusted person to sign it, and **this CLI cannot authenticate a human being**
- Scores are advisory only; built-in pixel comparison is off by default, and it carries no Huawei-side provider or device certification

So it splits "passes" from "deliverable." The official gate is stricter still: full delivery requires `verify=delivery_ready`, a current developer handoff, and no outstanding agent tasks. A demo, a self-test, a partial pass, an agent reporting itself done — none of them grant real delivery.

That is, I think, the most valuable design decision in the whole tool.

## The web side boots too, then three gates stop it cold

![The web startup chain and the three gates](/images/harmony-wb/fig4.png)

`npm install` pulled 451 packages in 17 seconds, `db:push` created the SQLite database in 28 milliseconds, the dev server was ready in 2.6 seconds, and `/login` returned 200 at 197 KB. The UI genuinely opens.

Everything past that is a wall:

**OpenCode version.** The README pins `opencode-ai@1.18.3`; this machine has `1.2.27` installed. AI employees and the integration bench depend on it, and with the version mismatch the full stack will not come up.

**DevEco and the SDK.** Real translation has to compile inside a HarmonyOS project. This machine has none.

**A physical device.** The device screenshot command fails immediately with `hdc must be an absolute executable file` — because hdc, HarmonyOS's debug bridge, is not installed at all.

None of the three is a bug. They are prerequisites: the tool assumes you already have a complete HarmonyOS environment, and what it manages is the migration itself.

## So what are the 80% and 95%?

Company figures. I cannot reproduce them, and the two repos do not ship the methodology to try: no sample size, no baseline project, no measurement scripts.

Only two things in those repositories are quantifiable:

1. **A visual standard**: `SSIM ≥ 0.85` and `MAE ≤ 0.12`, required on the full frame and on every mandatory ROI (this one lives in `VISUAL.md`)
2. **A process standard**: local approvals need a human signature, device conclusions must record failures and incompletes honestly, and merging code and knowledge stays a human decision

One is a threshold for "does it look the same." The other is a rule about who signs off. Neither of them is "how fast it translates."

## What they open-sourced is an acceptance machine

So back to the question in the title: can it migrate for you?

**It cannot move your code across. It can keep you honest about whether this migration counts as done.**

The translation itself is still work for an agent plus DevEco. What this tool governs is a different question: who, at what moment, with which evidence, against which threshold, decided that this step passed — and anything that failed stays on the record, not overwritten by the next success.

For a team already doing HarmonyOS migration, that is more useful than a translator, because the real cost of migration is not writing the code. It is ending up with "we changed it, and nobody can say whether we changed it correctly."

For anyone hoping for a one-click Android-to-HarmonyOS button, there is nothing here. The two repos total ninety thousand lines, and not a single line of it is a translation rule.

## Two designs worth stealing today

Whether or not you touch HarmonyOS, both of these travel:

**A self-test report must carry its own scope and a non-certification clause.** Theirs says "offline synthetic, no real build/device/acceptance" plus `quality_gate_granted: false`. Does your CI green light say that? If it doesn't, green only means "the machine finished."

**Grade the states, and never let a demo promote itself to delivery.** `demo_only` and `delivery_ready` are two distinct states; the former never becomes the latter no matter how cleanly it ran. This quarantines the most dangerous signal in the whole workflow — an agent announcing it is done — outside of delivery.

## Boundaries

I verified the orchestration layer and the web shell only: no DevEco, no HarmonyOS device, not one real business migration run. So I reproduced neither the 80% nor the 95%.

Both repos were created on 2026-11-18 and went quiet the same day, at 9 and 1 stars, with no license file. Read it as a one-shot open-source drop: you can see how they think, but don't count on a community maintaining it.
