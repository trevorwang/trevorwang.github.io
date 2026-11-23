---
title: "Hello World 打成 iOS 包：Compose 7.88 MB，SwiftUI 8.1 KB"
date: 2026-11-23T18:50:00+08:00
draft: false
categories: ["公众号"]
tags: ['Kotlin', 'Compose Multiplatform', 'iOS', 'KMP']
summary: "三套工程跑同一行 Hello World：SwiftUI 8.1 KB、纯 Kotlin 254 KB、Compose 7.88 MB。中间那 254 KB 把成本拆开了——Kotlin 运行时只花 245 KB，剩下 7.6 MB 全是 Compose 的渲染栈。"
cover:
    image: "/images/kmp-ios-hello-size/cover.png"
    alt: "Hello World 打成 iOS 包：Compose 7.88 MB，SwiftUI 8.1 KB"
    relative: false
---

这条我以前也不信，所以我建了三套工程。

同一个界面，一行居中的 Hello World：一套 SwiftUI 原生，一套 Kotlin Multiplatform 手搭 UIKit 控件，一套 Kotlin Multiplatform 加 Compose。同一条工具链、Release、arm64、不签名，打成 IPA 之后称重量。

**8.1 KB、254 KB、7.88 MB。**

首尾差了 993 倍。但更值得看的是中间那个 254 KB——它把「Kotlin 的成本」和「Compose 的成本」分开了。

![三套工程的 IPA 体积对比：SwiftUI 8.1 KB、纯 Kotlin 254 KB、Compose 7.88 MB](/images/kmp-ios-hello-size/fig1.png)

## 先说怎么搭的

环境全部是本机实跑：Xcode 27.0（Build 27A266a），iOS 27.0 SDK，Kotlin 2.4.21，Compose Multiplatform 1.13.0-rc01，JDK 21。

Compose 那版一个 `shared` 模块加一个 iOS 壳，界面只有一个 Composable：

```kotlin
@Composable
fun HelloScreen() {
    MaterialTheme {
        Surface(modifier = Modifier.fillMaxSize()) {
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                Text("Hello World")
            }
        }
    }
}
```

桥接就一个函数：

```kotlin
fun MainViewController(): UIViewController = ComposeUIViewController { HelloScreen() }
```

依赖只声明了 `compose.runtime`、`foundation`、`material3`、`ui` 四样。没有导航、没有序列化、没有网络库。

纯 Kotlin 那版是同一个框架、同一个桥接函数，只是界面不用 Compose，改成用 UIKit 摆一个 `UILabel`：

```kotlin
fun MainViewController(): UIViewController = UIViewController().apply {
    val label = UILabel(frame = CGRectMake(0.0, 0.0, 320.0, 44.0))
    label.text = "Hello World"
    label.textAlignment = NSTextAlignmentCenter
    view.addSubview(label)
}
```

原生那版一个 `ContentView`，一行 `Text("Hello World")`。

三个 Xcode 工程我都手写了 `project.pbxproj`，没走 IDE 向导——这样除了 UI 技术栈，其他变量都锁死。

## 四个口径，三套实现

体积这件事容易吵架，因为大家测的不是同一个东西。

| 口径 | SwiftUI | KMP 纯 Kotlin | KMP + Compose |
|---|---|---|---|
| 可执行文件 | 77.2 KB | 960.9 KB | **24.41 MB** |
| `strip -x` 之后 | 70.0 KB | 621.9 KB | **18.33 MB** |
| .app 整包 | 88.0 KB | 972.0 KB | **24.42 MB** |
| IPA（压缩） | **8.1 KB** | **253.5 KB** | **7.88 MB** |

![同一个 Hello World 在四个口径下的完整数字，三套实现并列](/images/kmp-ios-hello-size/fig3.png)

用户从 App Store 下载，看到的是 IPA 那栏。装到手机上占空间，看的是 .app。

值得注意的是 Compose 版这两个数差了整整三倍：可执行文件 24.41 MB，压成 IPA 只剩 7.88 MB，压掉 68%。因为它里面塞了大量符号和没剪枝的框架代码，压缩算法吃得很爽。原生那版基数太小，77.2 KB 压到 8.1 KB，压掉 89%，也改变不了量级。

## 把 Kotlin 和 Compose 拆开

这是我加第三套工程的原因。

**只换界面实现、别的一律不动**，Compose 版比纯 Kotlin 版多了 7.63 MB IPA。也就是说 Kotlin/Native 运行时本身只花了 **245 KB**，剩下 7.6 MB 全是 Compose 带来的。

![7.88 MB 的构成：Kotlin/Native 运行时 0.25 MB，Compose 与 Skia 7.63 MB](/images/kmp-ios-hello-size/fig2.png)

245 KB 买到的是 GC、协程调度、对象模型、标准库——对一个跨平台方案来说，便宜得不值一提。

7.63 MB 买到的是另一回事：

**Skia 渲染栈。** Compose 在 iOS 上不走 UIKit 绘制，它自己带了一套渲染引擎。图形后端、HarfBuzz 排版、字体处理、图片解码，这些在原生世界属于系统框架的东西，在 Compose 世界里得打进包里。

**Compose UI 和 Material3。** 布局系统、绘制管线、整套 Material 组件。哪怕只写了一个 `Text`，组件体系的代码也在。

从 framework 层面看差距更直白。同一个空壳，纯 Kotlin 的 release 静态库 **1.53 MB**，Compose 版 **90.5 MB**，差 59 倍。链接进 app 时链接器剪掉了大量用不上的东西，但 Skia 那一坨剪不掉，最后落在 7.6 MB 的落差上。

所以那句「Compose 体积大」，准确的说法是：**Kotlin 不占地方，Compose 的渲染栈才占。**

## 原生为什么能到 8 KB

因为它什么都没带。

SwiftUI 的 `Text` 背后是系统里的 UIKit、CoreText、CoreAnimation，这些从 iOS 1.0 就在手机里了，不在你的 IPA 里。你的包里只有自己那几个类和一个 `Info.plist`。

这也是这个对比看起来吓人的原因：它把「自带引擎」和「复用系统」的差别放大到了极致。

## 拿这个数字做什么判断

我不觉得 Hello World 的体积差能直接推导出「Compose 太重别用」。它测的是极端值，不是常态。

![固定开销与边际开销：Compose 的 7.9 MB 是一次付清的入场费](/images/kmp-ios-hello-size/fig4.png)

真实的账是这么算的：**7.9 MB 是一次付清的入场费，之后按写的量增长。** 一个真实 App 原生做到 40 MB、Compose 版做到 48 MB，是更常见的比例——业务代码、图片资源、第三方库这些会一起长，而这部分两边差不多。

换句话说，Hello World 比的是起跑线，不是终点线。

那什么时候这笔入场费真的会疼？

一是**极简工具类应用**。手电筒、单位换算，原生 8 KB、Compose 8 MB，在网络差的地区，下载意愿确实不一样。

二是**对首启速度敏感的场景**。包大意味着解压、映射、动态链接的开销都更大。

三是**分发渠道的体积门槛**。某些渠道对包大小有硬性限制。

反过来说，如果你本来就是个界面多、状态复杂、还要同时出 Android 的应用，这 7.6 MB 按「一套 UI 代码覆盖两个平台」来摊，其实很便宜。

## 顺手记下踩的四个坑

一是 Compose Multiplatform 的 Gradle 插件在 Maven Central 上**没有 1.13.0 正式版**，最新是 `1.13.0-rc01`，稳定线还是 `1.12.2`。写 `version "1.13.0"` 直接 `Plugin not found`。

二是从 1.6.10 起必须额外挂 `org.jetbrains.kotlin.plugin.compose`，光有 `org.jetbrains.compose` 不够，少这一行在配置阶段就被拦下。

三是编译能过不代表能跑。Compose 1.13 加了启动时的 plist 检查，`Info.plist` 里没有 `CADisableMinimumFrameDurationOnPhone` 就直接抛 `IllegalStateException` 崩掉。

这个 key 还不在 `INFOPLIST_KEY_*` 白名单里，用 `GENERATE_INFOPLIST_FILE=YES` 根本塞不进去，必须换成真实的 plist 文件。

四是纯 Kotlin 那套不能和 Compose 那套放同一个 Gradle 构建——两个 Kotlin 插件 classloader 会打架，报 `SwiftPMLockTaskAggregationBuildService cannot be cast`。拆成独立构建就没事了。

工程留在 `~/wechat/labs/kmp-size-compare`，三套工程和两个手写的 Xcode 壳都在，两条命令就能复现上面所有数字：

```bash
gradle :shared:linkReleaseFrameworkIosArm64
xcodebuild -project HelloCompose.xcodeproj -scheme HelloCompose \
  -configuration Release -sdk iphoneos CODE_SIGNING_ALLOWED=NO ARCHS=arm64
```

最后补一句：这套 Compose 工程我在 iPhone 17 模拟器里真跑起来了，屏幕上老老实实一个居中的 Hello World。不然量的只是个编译产物，不是应用。

你手上的项目有没有因为 KMP 的体积犹豫过？如果有，是卡在起跑线那 7.6 MB，还是后面涨上去的部分？
