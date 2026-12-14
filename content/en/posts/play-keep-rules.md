---
title: "One keep Rule Took Play's Optimization Pass Rate to 1.3%"
date: 2026-11-28T08:01:11+08:00
draft: false
categories: ["WeChat"]
tags: ["Android", "R8", "Google Play"]
summary: "From February 2027, Play checks optimization, obfuscation, and shrinking at 25% each. In a toy project, one package-level keep rule dropped optimization to 1.3%, obfuscation to 2.6%, shrinking to 3.9%, and blew the dex up from 2,292 bytes to 5,496."
cover:
    image: "/images/play-keep-rules/cover.png"
    alt: "One keep Rule Took Play's Optimization Pass Rate to 1.3%"
    relative: false
---

Starting February 2027, Google Play will check three numbers — code optimization, obfuscation, and shrinking — against a 25% bar each, and apps that miss can get throttled. I dropped one of those widely copy-pasted keep rules into my own toy project and the optimization pass rate fell to 1.3%. What that rule does is weld shut the other two numbers Play wants to see as well:

- **Whatever it shields, R8 cannot touch — not one byte.** Class names can't change, unreferenced methods can't be deleted, and the dex grows from 2,292 bytes to 5,496.
- **All three numbers collapse at once** — optimization 1.3%, obfuscation 2.6%, shrinking 3.9% — purely because the rule was written at package scope.
- **A project with R8 turned off has no ledger at all.** No `r8.json` is generated in the AAB, so Play can only guess from `mapping.txt`.

Those three aren't a feature list. They're what you actually lose when you upgrade.

First, let's be precise about the bar: 25% is a floor, not a recommendation.

## After February 2027, Play looks at three things

According to the Play Console technical quality requirements, packages uploaded from February 2027 must clear three thresholds at 25% each — optimization, obfuscation, shrinking — all measured on uncompressed dex size. The thresholds only apply to packages that are large enough: apps above 10 MB of DEX, games above 50 MB.

At the same date there's another item: memory thresholds. Foreground memory is capped at P90 by device RAM tier — 2 GB on a 4 GB device, 4.25 GB on a 16 GB device — and bitmap memory above 200 MB in the background trips it as well.

The third item, in April, is Zero-Tap sign-in restore.

Put the three together and Play isn't handing out "optimization suggestions." It's turning runtime quality into an admission requirement.

## Those three percentages are written by your own build

This mechanism gets almost no coverage in Chinese-language writeups: Play doesn't compute these numbers itself. It reads a file inside the AAB.

AGP 8.10 and its patch releases — the docs pointedly say 8.10.1, not 8.10.0 — write an `r8.json` into the AAB at build time, at `BUNDLE-METADATA/com.android.tools/r8.json`. With an older AGP, or a project that doesn't use R8, Play can't get it, and falls back to reading `mapping.txt`, and failing that to guessing from DEX characteristics.

I pulled mine out with `unzip -p app-release.aab BUNDLE-METADATA/com.android.tools/r8.json`. The structure is short:

![The stats fields inside r8.json](/images/play-keep-rules/fig2.png)

The three fields starting with `no` are the share that went unprocessed. Play wants the inverse: 87.5 means an optimization pass rate of 12.5%. The file also records its own version — mine was `9.5.29`, matching AGP 9.5.3.

The implication is blunt: that self-assessment is written by your build. However your build is configured and your rules are written, that's what gets filled in, and Play just reads it and checks it against the threshold. The docs add one caveat — in CI/CD or enterprise setups, the local build and the one actually uploaded can differ slightly.

## I ran all three cases

The project has two modules. `:lib` holds a class that is only ever created through reflection, and `:app` calls `Class.forName` with a class name assembled at runtime. Then I added a `:lib2` with a dozen classes calling each other, standing in for the kind of third-party SDK that "finds its entry point through reflection." Everything via `bundleRelease`, reading the same `r8.json` each time.

![Three cases side by side: how the percentages collapse](/images/play-keep-rules/fig1.png)

Case C first: switch `isMinifyEnabled` off and the AAB only contains `d8.json` — the `r8.json` file simply doesn't exist. Not one byte of a 2 MB dex has been processed, and you have no local number that tells you which band you'd be judged into.

A and B differ by exactly one rule. The `:lib2` classes were alive to begin with, but once `{ *; }` covers them, R8 can't change their names or delete a single uncalled method. The dex goes from 2,292 to 5,496 and all three percentages collapse together. I didn't invent that rule — I copied it from how plenty of SDKs do it, the `com.google.android.gms.**` shape.

Reading the table alone, A and B both look survivable. Convert it into "did you process 25% of the bytes" and B's problem surfaces: it's the only one of the three that falls straight through on optimization, at 1.3%, a factor of twenty off the bar.

## I didn't upload it, but the number still computes

What I have is a toy project with a dex of a few KB, nowhere near the 10 MB threshold, so the absolute percentages are meaningless. To work at realistic proportions you can back off and gate on the share that went unprocessed:

![Distance to the bar, derived from r8.json](/images/play-keep-rules/fig3.png)

Case A leaves 286 bytes unprocessed against a threshold of 573 — it passes. Case B leaves only 71 bytes unprocessed, but its threshold is 1,374, because the broad rule inflated the dex. That division is an approximation I derived backwards from the fields; the Play docs never spell it out step by step.

## When not to upgrade

I'm splitting this out because not everyone should move.

If your app's dex is under 10 MB, this threshold can't reach you — the reason to upgrade is new APIs and tooling, not compliance. Games start counting at 50 MB, same logic.

If you're still shipping with `isMinifyEnabled false` and getting away with it, don't rush to flip it on. Flipping it does give you a ledger, but reflection, serialization, and JNI all wake up at the same time, and the cleanup takes far longer than editing one rule.

The ones who should act now are the other kind: dex already past 10 MB, a rules file full of `-keep class xxx.** { *; }`, and nobody has ever unzipped the AAB locally. Ship that unchanged and it probably misses 25% in February 2027.

## Even Google admits half the responsibility sits with libraries

This was the part I least expected. Google wrote a dedicated page for library authors, and it opens by saying R8 can only optimize within the parameters it's given — and those parameters include the consumer keep rules pulled in by the libraries it depends on.

In other words: whether your app clears 25% is partly decided by the libraries you depend on. A library author drops in one package-level `{ *; }` and you have exactly two options — push in the library's issue tracker, or stack a harsher rule on top to override it.

A few of Google's recommendations to library authors, copied out: replace reflection with codegen (serialization and dependency injection especially — Hilt does exactly this); when reflection is unavoidable, keep only the entry points, not the whole package; and treat third-party dependencies the same way — don't write `-keep public class com.google.android.gms.** { *; }` just because "I call GMS." GMS ships its own narrow rules, and a broad rule swallows those narrow ones along with them.

Jetpack Keep annotations are still alpha. The idea is that you mark the reflection points and the rules are generated at build time. Right direction; whether it's usable in production is still open.

## That number stuck at 12.5%

Case A is already the cleanest configuration I can write, and its optimization pass rate is still 12.5%. The reason isn't the rules, it's that the project is too small: four classes, one entry point, and R8 has little to merge, inline, or delete. Small denominator, ugly percentage.

In an app with a dex past 10 MB this looks much better. But it also shows how unfriendly the 25% bar is to small projects: an SDK proper, a shell app, an internal tool — the code volume simply can't be compressed much, and no matter how clean your rules are, you may not clear it.

Play's page says the threshold applies to "non-negligible dex size," which is the most human sentence in the whole document. The problem is where that 10 MB line gets drawn — SDK-shaped apps delivered by small teams tend to land on both sides of it.

## Three things you can do right now

Unzip the AAB and read `r8.json`. It's one command, and getting those three numbers before you touch the rules beats deleting lines from `proguard-rules.pro` on instinct. While you're in there, read `configuration.txt` — it records which file each rule came from, including the ones your dependencies dragged in.

Treat `-keep class xxx.** { *; }` as a red light. For every one of them, ask "do I really need this entire package frozen?" The answer is usually a handful of entry classes and a few methods.

Don't disable the optimizer and post-process by hand just to game the metric. A package without `r8.json` is an estimated score in Play's eyes, and you won't even know which band you land in.

## So let me just say it

The 25% bar, I think, is drawn looser than the docs make it sound. The denominator is dex size, so as long as there's enough code and enough indirection, turning R8 on at all will clear it; a clean, lean SDK, on the other hand, is exactly what gets marked down.

What bothers me more is the layer it adds: library quality becomes app compliance risk. Whether your app ships, whether it gets throttled, starts to depend on whether the author of some library you depend on once wrote a package-level keep rule — and that decision is nearly invisible locally unless someone tells you to go read `configuration.txt`.

Unzip your AAB and look at `r8.json` — what are your three numbers? If one is well under 25%, is your first instinct to fix your own rules, or to go through the dependency list? Mine is the dependency list, because your own rules are usually more restrained than you think.
