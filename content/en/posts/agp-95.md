---
title: "AGP 9.5 Adds Nothing and Raises the Gradle Floor"
date: 2026-11-27T07:57:40+08:00
draft: false
categories: ["WeChat"]
tags: ["Android", "Gradle", "AGP"]
summary: "AGP 9.5.0 ships no new features and costs you a jump from Gradle 9.3 to 9.6. My four-target KMP project changed three numbers, touched no code, and compiled."
cover:
    image: "/images/agp-95/cover.png"
    alt: "AGP 9.5 Adds Nothing and Raises the Gradle Floor"
    relative: false
---

I ran the upgrade on the four-target KMP project I had on hand. Changed three numbers, compilation passed, not one line of code touched.

But one step along the way almost convinced me someone had tampered with the Gradle download. That is worth writing down more than the version itself.

First, what this release actually gives you. I went through the official page top to bottom and found three sections: compatibility, one experimental feature, fixed issues. The title reads Android Gradle plugin 9.5.0, with October 2026 in parentheses.

The experimental feature is automated backup and restore testing, off by default, behind a flag you have to turn on. Everything else worth reading is in the bug-fix column.

## The threshold is not actually on AGP

What stops you is the compatibility table. I copied it down:

![AGP 9.5 official compatibility floor: Gradle 9.6.0 minimum, API 37 maximum](/images/agp-95/fig1.png)

So bumping one minor AGP version means Gradle goes from 9.3 straight to 9.6. My project sat on 9.3.1, so that single step crosses three minor versions.

Gradle 9.6 has its own bill to pay. Its release notes say the file-based journal IO load was optimized, with clear gains on low-IOPS storage, the kind you mostly find on cloud CI runners. Configuration cache and console output got improvements too. For single-developer work on a local machine those are hard to measure, and I could not measure them below.

## Three lines of config, no code changes

All the changes land in two files.

In `gradle/libs.versions.toml`, agp goes from 9.1.1 to 9.5.3. In `gradle/wrapper/gradle-wrapper.properties`, the distribution becomes `gradle-9.6.0-bin.zip`.

The third change lives in that same file, and it is the easiest one to miss. Next section.

I left Kotlin 2.4.0 and Compose Multiplatform 1.11.1 untouched and let them collide with the new AGP head-on. Compilation passed, and none of the four targets needed a line changed.

The project is small: 108 Kotlin files, a bit over 8,700 lines, 8,500 of them in the shared module and only 47 in the androidApp layer. So the timings below only support one claim — the upgrade did not make the build slower.

With the build cache off and every task forced to re-run, three runs each, median: 5 seconds before, 4.5 seconds after. That difference sits inside the noise, and I will not dress it up as a performance win.

The artifact moved a little. Same debug build, same source, same parameters: 18,460 KB before, 18,620 KB after, 160 KB more, under one percent. I report that number without explaining it, because I did not unpack the APK to compare internals.

![Before and after: build median 5s to 4.5s, debug APK 18,460 KB to 18,620 KB](/images/agp-95/fig2.png)

## The checksum that made me think the package had been swapped

On the first attempt I just changed the distribution URL and ran. The wrapper refused to start:

> Verification of Gradle distribution failed!
> Your Gradle distribution may have been tampered with.

![The raw wrapper verification failure, next to the 9.6.0 value I checked on the official page](/images/agp-95/fig3.png)

Seeing the word tampered, my first thought was the proxy. Gradle downloads on this machine go through Clash, and any hop along the way can rewrite bytes.

So I checked the checksum page on gradle.org: the official sha256 for the 9.6.0 Binary-only ZIP is `bbaeb2fe…`, exactly what I had downloaded.

The file was clean, then, and the problem was in the project. The `distributionSha256Sum` line still pinned the old 9.3.1 value. I changed the URL and not the checksum, so the wrapper had no choice but to treat a legitimate upgrade as tampering.

The fix is copying the new value from the official page into that line. What is worth noticing is how intimidating the error is: one hard-coded constant makes you suspect the entire download path, when the truth is only that the URL and the checksum were not changed together.

## What actually has value is the fixes

That is my takeaway after reading the whole page. The feature column is empty; the bug-fix column carries real weight. I picked the few most relevant day to day:

![What AGP 9.5 fixed: desugar destroying obfuscation mappings, KMP missing AndroidX sources](/images/agp-95/fig4.png)

> l8DexDesugarLib destroys the obfuscation mapping: reads the full ~366 MB mapping.txt and rewrites it as a 25-byte "# L8 Desugaring Mapping…"

This hits every project with both desugaring and obfuscation enabled. A 366 MB mapping table rewritten as 25 bytes means the obfuscation record is gone, production crash stacks cannot be de-obfuscated, and the build reports nothing.

> KMP AndroidX sources are not downloaded without a separate non-KMP module

This one is most direct for KMP projects. Without a separate non-KMP module, AndroidX sources do not download, and stepping into an implementation shows you decompiled output.

Two more: removing the `ANDROID_PREFS_ROOT` environment variable still blocks the build; `generateReleaseRFile` warns under JDK 25. I reproduced neither, and only copied the official text into my notes.

One detail says a lot about how documentation and artifacts move at different speeds. The bug-fix list on that page stops at 9.5.1, while Maven already has four stable releases: 9.5.0, 9.5.1, 9.5.2, 9.5.3. The doc page lags what you can install, and Google has not written down what 9.5.2 and 9.5.3 fix.

## Should you upgrade at all

Nothing in this release gives you a reason to upgrade proactively. It grants no new capability; it only pushes you further down the road.

But the cost of not upgrading is rising. Gradle 9.6, API 37, Build Tools 36, JDK 17 — four hard floors. The day you need a library that only supports 37, or your CI image changes JDK, that gate lands on you all at once.

My choice was to upgrade now and leave it alone, because the window where it costs three lines, one build and a green check is cheap, and moving later costs far more.

One question to leave you with: in your project's wrapper right now, is that `distributionSha256Sum` line pinned or empty? If it is pinned, change all three places together when you upgrade, or next time you will be stuck at tampered and start by blaming the network.
