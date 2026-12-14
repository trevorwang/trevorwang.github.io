---
title: "How much can you trust AI to write Flutter?"
date: 2026-12-14T08:22:45+08:00
draft: false
categories: ["WeChat"]
tags: ["Flutter", "AI", "Benchmark"]
summary: "Flutter Bench is not a framework speed test — it grades AI coding agents on 14 real Flutter tasks, and the spread is brutal: 96% of runs pass state management, 0% pass Firebase Auth. Same leaderboard row: 94.4% average score, 42.9% pass-all-five."
cover:
    image: "/images/flutter-bench/cover.png"
    alt: "How much can you trust AI to write Flutter?"
    relative: false
---

On December 10 the Flutter team shipped something called Flutter Bench. Most Chinese write-ups filed it under "framework performance benchmark" and moved on. Read the page and it is nothing of the sort — it grades how well AI coding agents build Flutter and Dart applications.

The first screen of the leaderboard contains a set of numbers that stings: add state management to an app and 96% of runs pass. Firebase Authentication, Firebase Storage uploads, and adapting an Android-first app to Material *and* Cupertino conventions all sit at 0%.

![Pass rates across the 14 tasks](/images/flutter-bench/fig1.png)

## What it actually measures

The official phrasing is "measures how effectively AI coding agents and models create applications using Flutter and Dart." The unit under test is the agent-plus-model pair, not the Flutter engine.

Scale: 14 tasks, 22 agent and model setups, five independent trials per task, over 1,500 graded runs. The run is pinned to Flutter 3.50.0-0.1.pre and Dart 3.14.0-315.1.beta. Execution goes through Harbor, an open-source framework for containerized agent evaluation, and the compute lives on Kaggle.

Scoring is two weighted halves. Outcome takes 65% — does the app compile, run, pass unit, widget, integration and golden tests, and satisfy the functional and visual requirements. Quality takes 35% — strict-lint `dart analyze`, DCM (Dart Code Metrics) for dead code, widget complexity and leaks, plus project structure and idiomatic Dart.

The dataset, the graders and the golden reference solutions are closed source, for a reason stated plainly: publish them and models train on them, at which point a high score measures recall rather than capability. What is public is the methodology, the task list and a high-level description of every task.

## One leaderboard, three readings

![Three ways to read the same row](/images/flutter-bench/fig2.png)

The top row scores 94.4% on Result Score. The same row scores 64.3% on Pass@5 — nine of fourteen tasks passed at least once. Pass^5 is 42.9%: only six tasks passed all five attempts. A trial counts as a pass only when Outcome hits a perfect 1.0; no amount of code quality rescues it.

The team wrote down another thing worth repeating: the top five setups sit within about one point of each other, which is roughly the spread of a single setup across its own repeat runs. So "who is first" carries almost no information. What does carry information is cost — the cheapest setup, GPT-6 Luna, runs the full benchmark for $0.45; the most expensive, Fable 5.2 at max effort, costs $476.62. Three orders of magnitude.

The corollary follows: cranking up reasoning effort usually buys nothing. Claude Sonnet 5.5 at max gained about three points for almost ten times the cost. Fable 5.2 scored *lower* at max than at high while costing roughly four times as much.

## The 14 tasks split into three tiers

Tier one is largely solved: state management 96%, building a fitness app from a product spec 78%, adding a test suite 78%, routing and deep links 75%, fixing layout overflows 66%.

Tier two wobbles: localization 54%, local storage 47%. These look trivial and are not — date formats, plurals, persistence edge cases.

Tier three barely works at all: adding web support 14%, fetching from a REST API 11%, storing tokens securely 1%, and four tasks at 0% — Material and Cupertino adaptation, a Genkit endpoint on Cloud Run, Firebase Authentication, Firebase Storage uploads.

Look closely at the four zeros: their average scores are 84, 85, 86, 86. On score they trail the leader by ten points; on pass rate they trail by everything. The dividing line is "every functional requirement met" — miss one edge case and the whole trial is a fail.

The insights page adds a detail worth knowing before you trust a green run: roughly four in ten attempts introduce new lints, mostly unused code and minor idioms like `EdgeInsets` constructors. The app works, the task is done, and the Quality half still takes the hit.

## What I could reproduce on this machine

![Local reproduction log](/images/flutter-bench/fig3.png)

The dataset is closed, so "run the official bench" is not a thing anyone can do at home. What is reproducible is the slice of the rubric that does not depend on private fixtures. I picked the layout overflow task — 66% pass rate on the leaderboard — and rebuilt it here.

This machine runs Flutter 3.41.4 and Dart 3.11.1. The setup: a 320-point-wide viewport, three coupon cards in a `Row`, each pinned to 160 points wide. That overflows by construction. Then a widget test that pins the viewport to 320×568 and asserts `takeException()` is null — the smallest possible version of "it runs without errors" from the Outcome half:

```
Actual: FlutterError:<A RenderFlex overflowed by 192 pixels on the right.>
```

First run: 4.72 seconds, failed, 192 pixels of overflow.

Swap `Row` for `Wrap` — the fix an agent reaches for most often. Run again: passes, 1.43 seconds.

Then the Quality half. `flutter analyze --fatal-infos` reports no issues in 5.0 seconds. Add one unused `import 'dart:math';` and the process exits 1 with `unused_import` — that is the 35% penalty mechanism in practice: at the strict setting, warning-level problems are failures.

DCM, the ruler the official rubric names, does not install. `dart pub global activate dcm` fails twice, including once with a clean pub cache, both times inside the dependency tree: `realm_dart` refuses to compile against the current Dart, `ByteBuffer` cannot be assigned to `Uint8List`. No workaround attempted, and none found.

So the evidence boundary for this section is sharp. **Compilation, tests and static analysis can be verified here. Golden reference images, the full DCM rule set, LLM rubric scoring and human calibration cannot.** The official setup is five runs across fourteen tasks in Kaggle containers; that is not a one-machine reproduction.

## How to use these numbers

Split the work by task tier instead of picking a model by average score.

Hand off the inner-loop work: UI changes, state management, routing, tests. Pass rates there are 66% and up. The price of handing off is that you run the tests anyway, because "can do it" and "does it every time" sit more than twenty points apart in this data.

For external services and cross-platform adaptation, let the agent start and close the edges yourself. The Firebase zeros are not the model failing to write a call site. They are the model failing to satisfy everything at once: a guest cart that must survive signup, a checkout screen that has to block unauthenticated users, error paths that have to be handled. Miss one requirement out of ten and the trial scores zero.

Do not pay for "smarter." On this leaderboard the cost spread is a thousandfold and the score spread is ten points, half of which is repeat-run noise.

One number to keep: Pass^5 versus Pass@5 is a 21-point gap. A model that can do it once and a model that does it every time are not the same tool. Review your own code to the second standard.

## Boundaries

The leaderboard ran on Flutter 3.50.0-0.1.pre; this machine has 3.41.4, and stable is already at 3.50.3 as of December 10. Nine versions apart. The local reproduction shows the rubric is workable, nothing more — do not compare those timings to leaderboard numbers.

Of the 22 setups, only one was available here. There was no API budget to run all fourteen tasks end to end, and no second machine for comparison.

The four 0% tasks were confirmed by reading, not by running. Firebase and Cloud Run both need real accounts and real projects, which this reproduction did not have.
