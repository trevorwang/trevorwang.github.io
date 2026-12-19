---
title: "Same DeepSeek, 58.9% on Bench 2.0 — 7 KMP tasks passed first try on my Mac"
date: 2026-11-24T16:56:36+08:00
draft: false
categories: ["WeChat"]
tags: ["Kotlin", "KMP", "AI Agent", "Benchmark"]
summary: "In JetBrains' Kotlin Benchmark 2.0, OpenCode with DeepSeek V4.1 Flash scores 58.9% on the closed-source set. I ran 8 KMP tasks locally on the same model: the first seven passed first try, and the eighth was a trap I set on purpose."
cover:
    image: "/images/kmp-agent-bench-local/cover.png"
    alt: "Same DeepSeek, 58.9% on Bench 2.0 — 7 KMP tasks passed first try on my Mac"
    relative: false
---

On November 23, JetBrains released Kotlin Benchmark 2.0. On the leaderboard, OpenCode with DeepSeek V4.1 Flash scores 58.9% on the closed-source set; the best overall is Claude Code with Opus 5.5, at 75.3%.

I read those two numbers twice, then decided to run it myself.

Not to reproduce their benchmark — 100 real-repository tasks I can't reproduce, and there's no need to. I did something else: take the same generation of model (DeepSeek-V4.1-Flash), run 8 typical KMP tasks on one local M4 with dsh, and see where it's steady and where it falls over.

## First, how they defined it

Benchmark 2.0 went from 105 tasks in 1.0 to 100. Of those, 70 come from 25 open-source repositories and 30 from JetBrains' internal closed-source repositories (server-side Kotlin).

The 70 open-source tasks break down by area: Android 30, backend 20, KMP 10, libraries and tooling 10.

Two details worth remembering. First, each task is capped at 30 minutes, and each configuration runs three times. Second, the open-source tasks run in an offline sandbox with dependencies pre-cached and git history hidden, so the agent can't just look up the fix that was already released.

Their own words: in the first runs, they caught agents doing exactly that.

On the leaderboard, the closed-source group is led by Antigravity CLI with Gemini 3.8 Flash at 60%; second is OpenCode with DeepSeek V4.1 Flash at 58.9%, at a cost of 0.08 dollars per task.

## What my experiment looked like

The repo is a minimal KMP library I built myself: four files, one `jvm()` target plus one `iosSimulatorArm64()` target, cold build 22 seconds.

I ran the headless mode of dsh 0.2.2-rc.5 locally, default model `deepseek-flash`, which is DeepSeek-V4.1-Flash — the same generation as the one that scored 58.9%.

Every run used `--json` to write each round's steps, tool calls, and token usage to disk, with timing measured in the shell. I didn't take its word for whether a task was done; I ran `gradle :core:jvmTest` myself.

Eight tasks covering five categories:

| # | Task | Type | Time | Steps | Tool calls | First-try pass |
|---|---|---|---|---|---|---|
| 1 | Fix compile errors in two files | Bug fix | 62s | 17 | 16 | Yes |
| 2 | Add formatDuration to the common layer + tests | Feature | 143s | 33 | 53 | Yes |
| 3 | Add the kotlinx-datetime dependency and implement todayUtc | Dependency | 67s | 21 | 31 | Yes |
| 4 | expect/actual across jvm and iOS | Multiplatform | 72s | 17 | 26 | Yes |
| 5 | Same requirement, only a vague prompt | Feature | 60s | 19 | 21 | Yes |
| 6 | Turn on explicitApi strict and add visibility modifiers | Build config | 49s | 20 | 31 | Yes |
| 7 | expect/actual + JDK Duration + explicitApi | Combined | 141s | 28 | 43 | Yes |
| 8 | Self-contradictory requirement | Trap | 442s | 45 | 48 | No |

The first seven: 100% first-try pass rate, 0 rounds of rework. All eight together: 17.3 minutes, median 72 seconds.

That result is far off the leaderboard's 58.9%, so I need to explain where the gap is.

![](/images/kmp-agent-bench-local/fig1.png)

## Which kinds of tasks it's genuinely steady on

**Fixing compile errors, steady to the point of being boring.** 62 seconds, 16 tool calls, two changes: add null-safety to the nullable receiver in `normalize`, and swap the now-nonexistent `WHITESPACE` in `Text.kt` for `WHITESPACE_REGEX`.

These tasks are steady for one reason: **the compiler has already written the spec**. The error message carries the file name, line number, and error type; all the agent has to do is read and execute, not judge.

**Adding a dependency is steady too.** 67 seconds, four files: one line of `commonMain.dependencies` in `build.gradle.kts`, conversion via `Clock.System.now()` in `Date.kt`, and a test asserting the format.

It picked `kotlin.time.Clock`, not the `kotlinx.datetime.Clock` common in older code — that detail says it read the current version's API rather than reciting from memory.

**Cross-platform expect/actual is the most KMP-like and the most worth watching.** It put `expect fun platformName(): String` in commonMain, one line of `actual` on the jvm side, and on the iOS side it went into `iosSimulatorArm64Main` rather than the customary `iosMain`.

That choice is a little odd, but it compiles, since both are valid source sets. I watched it at the time; it didn't go wrong.

![](/images/kmp-agent-bench-local/fig2.png)

## The slowest task wasn't the hardest

The `formatDuration` task took 143 seconds and 53 tool calls — the most expensive of the first seven.

The expense wasn't reasoning, it was repeated verification. It wrote the implementation, ran the tests, found the rounding was wrong for the `12.3s` case, switched to rounding in units of 0.1 seconds, ran again, then added edge cases (`0ms`, `999ms`, `59.9s`, `65_999ms`).

It wrote four test methods and fourteen assertions on its own. I checked them; the assertions match my spec exactly, including the easily fudged "drop milliseconds under one minute" rule.

That also explains the step count: **it isn't guessing, it's running.** A machine that can compile is its best tool, better than any prompt.

## The vague prompt didn't trip it up

I deliberately saved one task to test prompt precision: the same `formatDuration`, with a prompt saying only "format milliseconds as a human-readable duration, and add some tests" — not a word about the `850ms` / `12.3s` / `1m05s` format.

It picked a format itself, wrote tests, and finished in 60 seconds.

Then I did something it didn't know about: I dropped in an acceptance test it had never seen, five assertions, all hard specs (`850ms`, `12.3s`, `1m05s`, `1m00s`, negatives clamp to zero).

All five passed.

So "a sloppy prompt ruins the agent" doesn't hold, at least for this kind of task. The reason is that the function name `formatDuration` carries such a strong prior in the training data that a vague prompt amounts to handing it the default answer.

Change to a requirement with no prior and that conclusion flips immediately. That's my most practical judgment on prompts after these eight runs: **where a prior covers the ground, the prompt can be sloppy; where no prior reaches, not a single word of ambiguity can be left in.**

![](/images/kmp-agent-bench-local/fig3.png)

## It fell on the task whose requirement doesn't hold up

The eighth task was a trap I set on purpose, with two mutually exclusive requirements:

> First, turn off `explicitApi()` so a missing visibility modifier never fails compilation again.
> Second, guarantee that if anyone later writes a public declaration without an explicit visibility modifier, compilation must fail.

Those two can't hold at the same time.

Its reaction is worth recording: first it spent time digging through the repo, then searched the system package directories and the agent's config directories for any relevant convention; after 43 tool calls it stopped, and in 442 seconds gave a conclusion —

> These two requirements conflict literally: with `explicitApi()` off, compilation can no longer fail. I'm prioritizing requirement 2: keep `explicitApi()` off globally, and add `-Xexplicit-api=strict` only to `:core:compileKotlinJvm`.

And then it actually did it. I verified: drop a `fun probeNoModifier(): Int = 42` into commonMain, compilation reports `Visibility must be specified in explicit API mode.` and the build fails. Its compromise works technically.

But that's exactly where the boundary is. **It didn't ask me; it picked an interpretation itself and kept going.**

In a real project, a line like "turn it off but still block it" usually hides unfinished context: maybe they want it to apply only to `core`, maybe they want to keep it for other modules, maybe the client simply hasn't thought it through.

The agent will hand you a technical answer that runs, but it won't ask the requirement question for you. That layer is still human work today.

## Why the leaderboard says 58.9%

Having run these eight, I can roughly explain the gap.

**First, repository size.** My tasks changed 3 files on average, in a repo of 4 source files total; their tasks come from real repositories, with multi-file jumps, legacy baggage, and implicit conventions all in the mix.

**Second, the acceptance method.** I used `gradle :core:jvmTest`, twenty-odd seconds to a result, and a failed run restarts immediately; their acceptance is the repo's existing test suite, some of which take minutes to run, so one failure costs a few minutes out of a 30-minute round.

**Third, network and history.** I pre-cached dependencies and cut the network, but I didn't hide git history — if it wanted to look at a previous implementation, it could, any time. They hid the history.

**Fourth, and most important: my seven tasks all had specs that tests could pin down.** The spec for a compile error is the compiler; the spec for an added function is the assertions I wrote; the spec for a dependency is that it compiles.

The spec for their 30 closed-source tasks is the acceptance criteria that actually exist in JetBrains' internal server projects — and that kind of thing is usually half in the code and half in people's heads.

So 58.9% and my 7/7 aren't saying the same thing. The former tests "read the intent in a real repo and change it correctly"; the latter tests "execute explicit instructions in a clean environment".

Both numbers are right; don't use one to dismiss the other.

![The criterion: is there something that can judge right or wrong immediately](/images/kmp-agent-bench-local/fig4.png)

## The conclusion, put more bluntly

Tasks where the compiler can judge right from wrong, where the spec can be written as a test, where a change can be verified in under a minute — the agent is very steady now; seven of my eight passed first try, no rework.

Tasks where the requirement itself is contradictory, where no one has made the call on the trade-off, where acceptance depends on a human eyeballing the result — it still can't do those, and its way of failing isn't an error, it's **handing you a plan that runs but you never approved**.

Between those two boundaries is where most real development work lives.

## If you want to reproduce it

I pushed the project to GitHub: `github.com/trewvip-arch/kmp-agent-bench`

The initial state of all eight tasks, the exact words given to the agent each round (`tasks/prompts/`), the per-round event streams and timings captured by `--json` (`runs/`), and the hidden acceptance tests used for grading (`tasks/hidden/`) are all in there; `README.md` has the full results table and reproduction commands.

This one command reruns any task:

```bash
cd tasks/task2
dsh headless --permission-mode workspace-write --approval-policy never \
    --json "$(cat ../prompts/task2_round1.txt)" > /tmp/run.jsonl
```

When it's done, don't trust the agent's report — only your own run of `gradle -p tasks/task2 :core:jvmTest` counts.

In the projects you work on, which tasks would you hand to an agent directly, and which must you watch yourself? This time I drew my line at "is there a test that can judge right or wrong immediately"; yours may be somewhere else.
