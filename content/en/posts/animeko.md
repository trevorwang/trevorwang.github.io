---
title: "animeko: 78% Shared Across Three Platforms, and the TV Variant Is a Separate Bill"
date: 2026-11-04T21:00:00+08:00
draft: false
categories: ["WeChat"]
tags: ['Kotlin', 'Compose Multiplatform', 'KMP']
summary: "I measured animeko directory by directory: 79 Gradle modules, 320,415 lines of production Kotlin, 77.7% shared across Android, desktop and iOS. More than a third of the remaining 22% is the Android TV variant — strip it out and sharing rises to 84.5%. Also cold build at 9m47s, and one counterintuitive case where a module split for speed became the second-slowest compile task."
cover:
    image: "/images/animeko/cover.png"
    alt: "animeko: 78% Shared Across Three Platforms, and the TV Variant Is a Separate Bill"
    relative: false
---

Lately I wanted a project big enough to test how far Compose Multiplatform actually stretches. I looked around and landed on animeko.

An anime tracker, 21,000+ stars, AGPL, Android / desktop / iOS in one repository. I cloned it and measured modules, code forking and build times one by one.

The conclusion up front: of 320,000 lines of production code, 77.7% is a single copy shared by three platforms. Of the remaining 22%, the largest block exists for Android TV.

## First, the size

The repo is 352 MB. 2,976 Kotlin files, 2,247 of them production code, 549,100 lines repo-wide. 79 Gradle modules.

Versions: Kotlin 2.4.10 with Compose Multiplatform 1.12.1, compileSdk 37, minSdk 26. Navigation, material3 and navigation3 are still on beta and alpha.

Seven top-level directories: `app` with 36 modules, `utils` 22, `datasource` 9, `danmaku` 4, `torrent` 4. Inside `app` there's another layer — `app/shared` holds all UI and business logic, while `app/android`, `app/desktop` and `app/ios` are just three packaging shells.

![animeko's scale: 79 Gradle modules, 549,100 lines of Kotlin, 320,415 lines of production code](/images/animeko/fig1.png)

## How the sharing rate was counted

I counted lines per source set, production code only, all test directories excluded.

`commonMain` is 248,817 lines, 77.7% of all production code. The platform side is 71,598 lines, broken down like this:

- `androidTv` 25,590 lines

- `main` (the Android app module) 14,667 lines

- `desktopMain` 10,576 lines

- `androidMain` 9,836 lines

- `jvmMain` 3,610 lines

- `iosMain` 3,219 lines

- `appleMain`, `nativeMain` and `skikoMain` together 3,077 lines

Which means that of the 22.3% platform code, more than a third is the TV variant.

Remove the TV branch entirely and sharing rises from 77.7% to 84.5%, with the platform side at 15.5%. That number says something specific: this isn't a three-platform project, it's a four-platform one. TV is its own branch with its own UI modules and its own compile graph.

The UI layer tells the same story. Under `app/shared`, a dozen-odd modules prefixed with `ui` plus `video-player` total 148,527 lines, 74.1% shared. Without the TV variant, 88.8%.

The clearest example is `ui-exploration`, the home screen's browse area with trending, schedule and continue-watching. Its `androidMain` contains exactly one file, ten lines, and the content is an empty `package` declaration.

Not a single line of Android code on that screen.

![77.7% shared across three platforms: 248,817 lines in commonMain versus 71,598 on the platform side](/images/animeko/fig2.png)

## The fork stops at the lowest layer

There are 130 `expect` declarations repo-wide, 359 `actual` implementations, plus 26 `actual typealias`. Actuals outnumber expects 2.7x because one `jvm` or `native` actual can cover several targets at once.

What's worth looking at is where the fork happens.

Danmaku subtitles need text measured by font size and then drawn into a bitmap. They didn't write the whole danmaku system twice per platform — they forked exactly one function, `createDanmakuImageBitmap`, which turns a text layout result into a bitmap. The Android side uses `Bitmap.createBitmap`; the Skiko side uses `Surface.makeRasterN32Premul`.

Lane layout, the scheduling between scrolling and fixed comments, overlap avoidance — all of it stays in `commonMain`.

`BackHandler` is the same story. Android resolves it with an `actual typealias` to Jetpack's implementation; on Skiko they hand-wrote twenty-seven lines.

The lower you fork, the more you can share. That sounds like common sense, but real projects often do the opposite: fork the Activity, fork the ViewController, and by then it's too late.

## 79 modules, build scripts averaging 70 lines

The easiest way for a multi-module repo to rot is every `build.gradle.kts` growing its own configuration.

Not here. The repo has a `build-logic` with nine convention plugins applied 83 times across the codebase (`ani.kmp-compose` 38 times, `ani.kmp-library` 25, `ani.jvm-library` 9).

The result: across 79 modules, build scripts average 70 lines, median 37, and 57% are under 40 lines.

![Build script sizes across 79 modules: 70 lines average, 37 median](/images/animeko/fig3.png)

A few details in those plugins worth stealing: four custom hierarchy templates, a type hook via `withType(KotlinBasePlugin)`, six `mustRunAfter` declarations to fix Compose resources generation races, and `FAIL_ON_PROJECT_REPOS` at the repo level so no module can add its own repository.

## How long a build takes

I ran it locally: M4, Gradle 9.3.1.

`:app:android:assembleDebug` cold is 9 minutes 47 seconds, with 1,173 of 1,314 tasks actually executing. Same state again: 1 minute 18. Nothing changed: 1 second. One line in `ui-foundation`: 7 seconds.

The output is `default` and `tv` flavors, each with arm64 and universal packages — four APKs, 77.66 MB and 79.82 MB.

The TV branch shows up again at packaging: one `assembleDebug` produces four APKs and half of them are TV.

![Android build times and artifacts: 9m47s cold, four APKs](/images/animeko/fig4.png)

## Splitting modules is not the same as splitting build time

Here's the counterintuitive number.

By task duration, the second slowest is `app-lang`'s `compileAndroidMain` at 14.98 seconds, just behind first place `app-data` at 15.58.

What is `app-lang`? Pure language files, no third-party dependencies, referenced in exactly three places repo-wide. Its build script even carries a comment saying it was extracted to make the project compile faster.

It's slow not because it's big, but because `app-platform`, `ui-foundation` and `app-data` all re-export it via `api`. Anything upstream changes, it recompiles; the moment it recompiles, everything downstream waits.

Module splitting saves you "change A without rebuilding B". It doesn't save you "A is depended on by everyone, so A always runs first".

Most writing on modularization only covers the first half.

## How the player fits into three platforms

`VideoPlayer` exposes a single function: `@Composable expect fun VideoPlayer(player: MediampPlayer, modifier: Modifier)`.

One actual per platform. On Android it's `ExoPlayerMediampPlayer` wrapping a SurfaceView, with libass attached for subtitles; on desktop it's mpv, falling back to VLC on Intel Macs; on iOS it's AVKit, bridged through `UIKitView` into a Swift layer.

Interestingly, the `mediamp` playback abstraction isn't in this repo. It's a separate project under Apache 2.0, pulled in by Maven coordinates, with `includeBuild` swapping in sources only for local debugging.

Danmaku and the player aren't hard dependencies either. `VideoScaffold` takes a parameter `danmakuHost: @Composable BoxScope.() -> Unit = {}` so anything can be stacked onto the player from outside. That's why `video-player` depends on `danmaku-api` but not `danmaku-ui`.

One slot parameter, and two subsystems come apart.

## It also ships thirty documents

This is the part that surprised me most, and the part most worth copying.

Under `docs/contributing/` there are 30 markdown files, 3,195 lines: architecture, code style, the media framework, danmaku, playback analytics, TV focus, image captchas, testing conventions. Each has class-level code maps and call flows.

`AGENTS.md` even sets rules for AI-written code: comments describe only the current design and constraints, never development narrative like "changed to…" or "no longer…"; screenshot evidence never enters the repo, it goes to a GitHub attachment and gets linked; UI verification prefers reusable Compose tests over driving a real window.

A 21,000-star project writing down how to instruct AI into its repo says more about its engineering culture than the code structure does.

## Two things I didn't get

I didn't get desktop compile times. The repo requires `jvm.toolchain.vendor=jetbrains` because desktop uses JCEF for an embedded browser.

My machine only had Android Studio's bundled JBR 25, no 21. Switching to Amazon Corretto 21 made `compileKotlinDesktop` fail with `Unresolved reference 'jetbrains.cef'`.

iOS framework linking also didn't work. Not the project's fault — Xcode 27.0 on this machine has broken `IDESimulatorFoundation` plugins, and `xcodebuild -showBuildSettings` exits with code 70. The Kotlin side did compile: `compileKotlinIosSimulatorArm64` finished in 44 seconds.

So every number above is Android-side and source-side. I can't say a word about desktop or iOS runtime cost.

## My read

Whether Compose Multiplatform can carry a commercial project is a question people keep asking. This repo's answer isn't "yes" — it's "it carries 320,000 lines of production code, at the cost of 22% platform code, one set of convention plugins, and thirty documents".

That 22% is the real cost, and a third of it is still the TV variant. Pushing the sharing rate higher requires being willing to compress platform differences all the way down to atomic operations like `Bitmap.createBitmap`.

Most projects stall not because the technology can't do it, but because nobody wants to admit that TV, car head units and desktop windows — the "extra form factors" — deserve their own line item.

How many lines does the platform directory take in that multi-platform project of yours? Above 30%, and "one codebase, every platform" is basically a slogan.
