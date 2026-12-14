---
title: "AGP 9's Keep Rule: The Class Survives, the Constructor Doesn't"
date: 2026-11-27T07:33:58+08:00
draft: false
categories: ["WeChat"]
tags: ["Android", "R8", "AGP"]
summary: "Since AGP 9.0, keeping a class no longer keeps its default constructor. On a 15 KB probe app bumped to 9.5.3 the release build came out fine and the constructor was gone from the dex."
cover:
    image: "/images/agp9-keep-rules/cover.png"
    alt: "AGP 9's keep rule: the class survives, the constructor doesn't"
    relative: false
---

I put together a 15 KB probe app on this machine, bumped it to Android Gradle Plugin 9.5.3, and the release build came out exactly as before. The constructor for that one class was gone from the dex.

Let me be precise about what I actually saw. `adb devices` on this machine returns nothing — there is no emulator. What I have is the decompiled dex, where only `MainActivity`'s constructor is left, and `usage.txt`, which records `public void <init>()` as removed. The `NoSuchMethodException` at runtime is an inference from those two facts. It is not a stack trace I laid eyes on.

The rule that triggers it is one line, and it's a line I've written a hundred times:

```
-keep class com.demo.lib.ReflectTarget
```

The class survives, the name stays unobfuscated, and `greet()` being removed is ordinary shrinking. What disappeared is the default constructor. Starting with Android Gradle Plugin 9.0, "keep a class" no longer means "keep its default constructor too."

## 9.0 flipped three switches at once

According to the release notes updated November 26, 2026, one table flipped three Gradle property defaults from `false` to `true`. On the first one:

> Allows R8 to keep less by not implicitly keeping the default constructor when a class is kept. That is, `-keep class A` no longer implies `-keep class A { <init>(); }`

The third one is aimed at library authors: if a consumer keep file still contains global switches like `-dontoptimize` or `-dontobfuscate`, publishing the library now fails outright. The docs say the point is to stop one library from holding back optimization for the entire app.

The second is blunter still — `getDefaultProguardFile()` only accepts `proguard-android-optimize.txt` now. The old file is simply not recognized.

All three follow one idea: stop people from blocking R8 where it should be optimizing. The price is that every rule from the past which "kept it, but not all of it" now shows its true colors.

A note on the new syntax while we're here. Since AGP 9.3 the release block can be written as just `optimization { enable = true }` — code and resource shrinking together, with the default `proguard-android-optimize.txt` pulled in automatically.

Custom rules go in `src/release/keepRules/` by convention, with a `.keep` suffix. That's how my probe is set up, and it's cleaner than the old `isMinifyEnabled` plus `proguardFiles` pair.

## I tried it on one app and one library

Two modules. `:lib` holds a `ReflectTarget` class; `:app` reflects it with a non-constant class name: `Class.forName("com.demo.lib." + "Reflect" + suffix)`, with the suffix supplied at runtime. R8's static analysis cannot see who the target is. Only the keep rule can save it.

Three arms, each one an actual release build, methods counted with `dexdump`:

![Three arms: group A loses one constructor in the dex](/images/agp9-keep-rules/fig1.png)

The table settles it. Group A is missing exactly that one constructor. Group B flips the switch back and it returns immediately. Group C leaves the switch alone and only writes the rule out in full — identical result to B.

The fix costs 24 bytes and grows the APK by 0.15%. Here's the part that isn't symmetric: skip those few characters and the `newInstance()` reflection path breaks in release, while the debug build never blows up at all.

## `usage.txt` tells you outright what it deleted

AGP drops R8's removal record at `app/build/outputs/mapping/release/usage.txt`. In the A run, three lines sit under `ReflectTarget`:

![The three members removed, as listed in usage.txt](/images/agp9-keep-rules/fig2.png)

`name` and `greet()` being removed doesn't surprise me — reflection only touches the constructor. The third line is the new one. If a release build starts crashing for no obvious reason after an upgrade, open this file first. It's far faster than guessing which rule you missed.

The same directory holds `configuration.txt`, the full configuration R8 actually consumed, annotated with which line your rules landed on and which file they came from. The docs call these two artifacts the starting point for any investigation. Skipping them is flipping R8's switches with your eyes closed.

## Same rule, no crash in the demo

The first version of my probe worked. Same rule, build passed, constructor still in the dex. I nearly concluded the whole new rule was a bluff.

The difference was the class name. Version one had `Class.forName("com.demo.lib.ReflectTarget")` — a literal constant. R8's constant-string reflection analysis resolved the target and kept the class together with its constructor on your behalf. Assemble that name at runtime and the constructor vanishes on the spot.

This is worth remembering more than the rule itself. When you confirm in a minimal demo that "the rule is enough," you are probably validating R8's analysis, not your rule. In production that class name gets assembled from config, from annotations, or from a string pushed by a server. R8 can't see any of it. What's left is the line you wrote.

![Constant class name versus runtime class name](/images/agp9-keep-rules/fig3.png)

## The other two: one hard failure, one silent

`getDefaultProguardFile("proguard-android.txt")` now fails at build time. The error, copied verbatim:

> `getDefaultProguardFile('proguard-android.txt')` is no longer supported since it includes `-dontoptimize`, which prevents R8 from performing many optimizations.

That one is easy. The error is in your face and you change a single string.

The consumer rule change splits into two cases, and I tried both.

Source dependency in the same repository: `:lib`'s `consumer-rules.pro` contains `-dontoptimize`. The build stops at `:lib:exportReleaseConsumerProguardFiles` with a message that leaves nothing ambiguous — this global option does not belong in a consumer configuration.

Swap in a prebuilt jar instead (I hand-rolled one with the same `-dontoptimize` inside `META-INF/proguard/rules.pro`) and the build passes. The console says nothing at all. All it leaves behind is a comment in `configuration.txt`: `# REMOVED CONSUMER RULE: -dontoptimize`.

The first case forces you to fix it on the spot. The second quietly strips the rule out. If a third-party library you depend on still ships a global switch in its consumer rules, you get no signal whatsoever — its keep rules simply stop applying.

![Source dependency fails hard, prebuilt dependency is dropped silently](/images/agp9-keep-rules/fig4.png)

## Three things worth doing before you upgrade

First, sweep every `-keep class X` in the repo. Wherever that class is created reflectively or by deserialization, add `{ <init>(); }`. The lazy version is to always append a member list and never leave a bare class name.

Second, run a release build and read `usage.txt`. Look for members you expected to be there sitting in the removal list. That file is more accurate than any static check — it's R8's own ledger.

Third, if you publish libraries, audit `consumer-rules.pro` for `-dontoptimize`, `-dontobfuscate`, `-dontshrink`. If they're there, move them to the app module or replace them with narrower rules.

Google also ships an `r8-analyzer` skill — `android skills add r8-analyzer` installs it and it will flag rules that are too broad or redundant. I didn't use it this time; I had too few rules for it to have anything to scan.

## So let's be blunt

There's nothing to complain about in the rule itself. `-keep class A` quietly preserving a constructor that might never be called was the compiler making a decision on your behalf. Handing that decision back to you is fine — the cost is that every configuration which "happened to work" now has to be re-examined, and no compiler is going to remind you to do it.

My one real complaint is how the third change was handled. Source dependency fails hard, prebuilt dependency plays dumb. The same mistake gets two different attitudes, and the entire gap between them is covered by a single comment line in `configuration.txt`. How many teams are going to read that line?

Which leaves me with a question: when did you last touch `proguard-rules.pro`? If the answer is "when I upgraded AGP" or "when production crashed," this batch of changes is probably going to find you in a way you won't enjoy. And in your project, are keep rules centralized in the app module, or does each library module carry its own? I'd push for the latter — rules travel with the code, and when something breaks you at least know where to look.
