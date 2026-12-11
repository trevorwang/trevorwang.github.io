---
title: "KMP 不用 ObjC 中间层了，Swift 那边长什么样？"
date: 2026-12-10T08:33:13+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "KMP", "Swift"]
summary: "同一份 Kotlin 声明，Swift export 导出成 Int32?、async throws 和带类型的 Flow，569 行接口里没有一个 KotlinInt；泛型擦除、自定义集合、嵌套 Type 三条限制实测都撞上了。"
cover:
    image: "/images/swift-export/cover.png"
    alt: "KMP 不用 ObjC 中间层了，Swift 那边长什么样？"
    relative: false
---

2026 年 12 月 9 日，JetBrains 宣布 Swift export 进入 Beta（Kotlin 2.5.0 起）。博客作者 Ekaterina Petrova 写道，它可以直接上生产，而且 Beta 阶段改设计还来得及，所以现在就该迁。

我建了个最小 KMP 工程，从开启开关到 Swift 里跑出结果，全程走了一遍。这篇写它到底把哪层肉切掉了，以及哪里会绊住你。

## 前提先摆清楚

![四步跑通与耗时](/images/swift-export/fig1.png)

要 Kotlin 2.5.0、Xcode 16 以上、部署目标 iOS 18 以上。还有一条容易漏：**不支持 CocoaPods**，用它的工程得先搬到 SPM 或者直连。

本机 JDK 21 + Gradle 9.8.1 + Xcode 27.0，第一次导出 1 分 50 秒（大头是下载 konan 工具链），之后改一行 Kotlin 再导 14 秒。Swift 那边编译 5.5 秒，跑起来 0.8 秒。

## 一个 Int?，两种长相

![两套导出的签名对照](/images/swift-export/fig2.png)

左边是旧路：`Int?` 变成 `SOCInt * _Nullable`，Swift 里要拆盒子；`suspend` 函数变成 `completionHandler` 回调；`Flow` 只留一个 `id<SOCKotlinx_coroutines_coreFlow>`，元素类型是空的。

右边是 Swift export：`Int32?`、`async throws`、`any KotlinTypedFlow<LoadingState>`、`[Point]`。

顺手数了两个文件的规模：ObjC 头 588 行、里面 183 处 `KotlinInt` / `nullable` / 属性标注；Swift export 生成的接口文件 569 行、108 个公开声明。行数差不多，但后者一个 `KotlinInt` 都没有。

## sealed class 变成编译期能穷举的 enum

![sealed 在 Swift 里的样子](/images/swift-export/fig3.png)

这个改动我觉得最值。Kotlin 那边声明三种状态，Swift 这边 `switch state.sealedType()` 三个分支写完，**没有 default**。将来 Kotlin 里多一个子类，Swift 直接编译报错——不是上线后才发现漏了分支。

有个小瑕疵：生成的代码里还留了 `default: fatalError()`，Swift 编译器会警告「default will never be executed」，一堆警告刷满日志，不影响功能。

## 真跑起来的输出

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

六类 API 全过：可空整型、顶层函数、`List`/`Map`、`suspend`、`Flow`、`sealed`、`enum`、接口和类。这是在本机 macOS 上跑的同一份 Kotlin/Native 产物，不是模拟器截图。

## 三条限制我确实撞上了

![三条复现的报错](/images/swift-export/fig4.png)

官方列的限制我逐条试了，三条一次就中：

**泛型被擦掉。** `class Box<T>(val value: T)` 导出来是 `public var value: (any _KotlinBridgeable)?`，参数类型没了。想按直觉写 `let n: Int32 = boxed.value`，编译器原话：`cannot convert value of type '(any _KotlinBridgeable)?' to specified type 'Int32'`。

**实现了 List 的类不是数组。** `class Playlist(...) : List<String>` 导出成一个独立类，只有 `size`、`_get(index:)`、`contains`；直接赋给 `[String]` 报 `cannot convert value of type 'com.lazy.shared.Playlist' to specified type '[String]'`。JetBrains 的博客里写着这一块正在重做。

**嵌套类型叫 Type。** JetBrains 官方文档提到，这种命名得换掉。实测 `class Outer { class Type }` 会让生成的 Swift 编译不过：`type member must not be named 'Type', since it would conflict with the 'foo.Type' expression`。官方给的解法是用 `@ObjCName` 换个名字。

第四条我没撞上：官方写「enum class 实现 sealed interface 时生成的 Swift 编译不过」，我这套最小工程导出来照样编译。可能是 2.5.0 已经修了，也可能要更复杂的形状才触发——复现不了，就不写成结论。

## 迁移要付的账

- **泛型靠 wrapper 绕。** 官方建议从 Kotlin 侧暴露非泛型类型或带类型的包装，别指望 Swift 里还能 `Box<Int>`。
- **集合类要改 API。** 自定义 List 实现得换成直接返回 `List<String>` 的函数。
- **CocoaPods 工程先搬家。** 这一步跟 Swift export 无关，但它挡在前面。
- **SKIE 和 KMP-NativeCoroutines 有现成路径。** 据官方迁移指南，两个库都有对应迁移步骤，后者还提供兼容模式，能让现有调用点先别改。

## 边界

只测了 SPM 集成这一条路（Gradle 生成一个自包含的 Swift package，iOS 侧当普通依赖加进去）；Xcode 直连那种「Xcode 构建时调 Gradle」的方式没测。

没做 iOS 模拟器或真机的 UI 联调，只在 macOS 上把逻辑跑通了——同一份 xcframework 里有 ios-arm64 和模拟器切片，但我没起 App。

另外，官方提到「Swift 接口紧凑，AI agent 需要的上下文更少」，这条我没法量化验证，只当它是官方判断。

整套东西不大：Kotlin 侧五个文件，Swift 侧一个 `main.swift`。照着官方那个 swift-export-sample 仓库起一个，十分钟就能跑出自己的第一版。
