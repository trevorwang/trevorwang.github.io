---
title: "Kotlin dropped the Objective-C middle layer. What does Swift actually see?"
date: 2026-12-10T08:33:13+08:00
draft: false
categories: ["WeChat"]
tags: ["Kotlin", "KMP", "Swift"]
summary: "Swift export turns Int? into Int32?, suspend functions into async throws, and Flow into a typed AsyncSequence. 569 generated lines, zero KotlinInt. I also reproduced three of the four documented limits."
cover:
    image: "/images/swift-export/cover.png"
    alt: "Kotlin dropped the Objective-C middle layer. What does Swift actually see?"
    relative: false
---

On December 9, 2026, JetBrains announced that Swift export has reached Beta, starting with Kotlin 2.5.0. In the announcement, Ekaterina Petrova writes that it is ready for production use, and that the Beta window is the moment to change the design if something is wrong. That is an argument for migrating now rather than later.

So I built the smallest possible KMP project and walked the whole path: flip the switch, export, compile on the Swift side, run it. This post is about which layer of fat actually gets cut, and where you will still trip.

## What you need first

![Four steps and their timings](/images/swift-export/fig1.png)

Kotlin 2.5.0, Xcode 16 or newer, deployment target iOS 18 or newer. One requirement is easy to miss: **CocoaPods is not supported**, so a project built on it has to move to SPM or direct integration first.

My machine runs JDK 21 with Gradle 9.8.1 and Xcode 27.0. The first export took 1 minute 50 seconds, most of it downloading the konan toolchain. After that, changing one line of Kotlin and re-exporting takes 14 seconds. The Swift consumer compiles in 5.5 seconds and the binary finishes in 0.8 seconds.

## One `Int?`, two different shapes

![Signature comparison across the two export paths](/images/swift-export/fig2.png)

On the left, the old road: `Int?` becomes `SOCInt * _Nullable` and Swift has to unbox it. A `suspend` function becomes a `completionHandler` callback. `Flow` collapses into `id<SOCKotlinx_coroutines_coreFlow>`, with the element type erased.

On the right, Swift export: `Int32?`, `async throws`, `any KotlinTypedFlow<LoadingState>`, `[Point]`.

I counted both artifacts. The Objective-C header is 588 lines and contains 183 occurrences of `KotlinInt`, `nullable` or attribute annotations. The generated Swift interface is 569 lines with 108 public declarations, and not a single `KotlinInt` in it. Similar size, completely different surface.

## A sealed class becomes an enum you can exhaust

![How sealed classes land in Swift](/images/swift-export/fig3.png)

This is the change I value most. Declare three states in Kotlin, and on the Swift side a `switch` over `state.sealedType()` covers all three cases with **no default branch**. Add a fourth subclass in Kotlin later and the Swift code stops compiling, instead of shipping and silently falling through.

One rough edge: the generated code still carries a `default: fatalError()`, so the Swift compiler warns that "default will never be executed". Harmless, but it fills the build log.

## What it looks like when it runs

```
optionalScore -> Optional(42) 静态类型是 Int32? = Optional<Int32>
describe -> (3, 4)
points -> [Point(x=1, y=2), Point(x=3, y=4)]
tags -> ["swift": 2, "kmp": 1]
greeting -> 你好，小懒哥
state: 加载中
state: 成功 -> 三毛
Platform.allCases -> ["IOS", "ANDROID", "DESKTOP"]
greet -> 你好, Swift
clock.now -> 1700000000
```

Six categories of API all pass: nullable primitives, top-level functions, `List` and `Map`, `suspend`, `Flow`, `sealed`, `enum`, interfaces and classes. This ran on macOS against the same Kotlin/Native output that the iOS slices are built from, not a screenshot of a simulator.

## Three limits I hit first try

![Errors reproduced from the documented limits](/images/swift-export/fig4.png)

The announcement lists four limitations. I went through them one by one and three of them fired immediately.

**Generics are erased.** `class Box<T>(val value: T)` exports as `public var value: (any _KotlinBridgeable)?`, with the type parameter gone. Writing the natural `let n: Int32 = boxed.value` produces `cannot convert value of type '(any _KotlinBridgeable)?' to specified type 'Int32'`.

**A class that implements `List` is not an array.** `class Playlist(...) : List<String>` becomes an independent class exposing only `size`, `_get(index:)` and `contains`. Assigning it to `[String]` gives `cannot convert value of type 'com.lazy.shared.Playlist' to specified type '[String]'`. The announcement says collection export is being reworked.

**A nested type named `Type`.** The official documentation mentions that this naming has to change. In practice, `class Outer { class Type }` makes the generated Swift fail to compile: `type member must not be named 'Type', since it would conflict with the 'foo.Type' expression`.

The fourth one did not reproduce for me. The announcement says an enum class implementing a sealed interface produces Swift that does not compile; my minimal project exported and compiled fine. Either 2.5.0 already fixed it, or it needs a more specific shape. Since I could not reproduce it, I am not writing it down as a conclusion.

## The migration bill

- **Generics need a wrapper.** Expose non-generic types or typed wrappers from the Kotlin side; do not expect `Box<Int>` on the Swift side.
- **Collection classes need API changes.** A custom `List` implementation should become a function returning `List<String>`.
- **CocoaPods projects move first.** That step has nothing to do with Swift export, but it sits in front of it.
- **SKIE and KMP-NativeCoroutines have paths.** The migration guide covers both, and the latter offers a compatibility mode so existing call sites can stay untouched for a while.

## Boundaries

I tested only the SPM integration: Gradle emits a self-contained Swift package, and the iOS side adds it as an ordinary dependency. The direct integration route, where Xcode invokes Gradle during its own build, was not tested.

I also did not wire this into an iOS app UI on a simulator or device. The logic ran on macOS. The generated xcframework does contain ios-arm64 and simulator slices, but no app was launched.

The announcement also claims that a compact Swift interface means less context for AI agents. I have no way to quantify that, so I treat it as their claim, not a measurement.

The whole thing is small: five Kotlin files and one `main.swift` on the Swift side. Start from the official swift-export-sample repository and you can have your own version running in ten minutes.
