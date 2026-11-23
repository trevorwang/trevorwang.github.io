---
title: "animeko：78% 的代码三端共用，TV 版是另一笔账"
date: 2026-11-04T21:00:00+08:00
draft: false
categories: ["公众号"]
tags: ['Kotlin', 'Compose Multiplatform', 'KMP']
summary: "把 animeko 的 79 个模块、32 万行生产代码逐目录量了一遍：77.7% 三端共用，剩下 22% 里三分之一强是 Android TV 变体，摘掉 TV 能抬到 84.5%。冷构建 9 分 47 秒，还有个反例——拆出来的 app-lang 模块，成了第二慢的编译任务。"
cover:
    image: "/images/animeko/cover.png"
    alt: "animeko：78% 的代码三端共用，TV 版是另一笔账"
    relative: false
---

这两天想找个够大的项目，看看 Compose Multiplatform 到底能撑多大。翻了半天，落在 animeko 上。

追番用的，两万一千多星， AGPL 协议， Android、桌面、 iOS 三端同一个仓库。我 clone 下来，把模块、代码分叉、编译耗时挨个量了一遍。

结论先放这儿：三十二万行生产代码里，百分之七十七是三个平台共用的一份。剩下那 22%，最大的一块是给 Android TV 准备的。

## 先把规模摊开

仓库 352 MB。 Kotlin 文件 2,976 个，其中生产代码 2,247 个，全仓 549,100 行。 Gradle 模块 79 个。

版本是 Kotlin 2.4.10 加 Compose Multiplatform 1.12.1， compileSdk 37， minSdk 26。导航、 material3、 navigation3 这几个还挂在 beta 和 alpha 上。

七个顶层目录：`app` 36 个模块、`utils` 22 个、`datasource` 9 个、`danmaku` 4 个、`torrent` 4 个。`app` 里还分一层，`app/shared` 放全部 UI 和业务逻辑，`app/android`、`app/desktop`、`app/ios` 只是三个打包壳。

![animeko 的规模：79 个 Gradle 模块、549,100 行 Kotlin、320,415 行生产代码](/images/animeko/fig1.png)

## 共用率是怎么算的

我按 source set 逐个目录数行数，只算生产代码，所有测试目录排除。

`commonMain` 248,817 行，占全部生产代码的 77.7%。平台侧那段 71,598 行，拆开是这样：

- `androidTv` 25,590 行

- `main`（Android 应用模块） 14,667 行

- `desktopMain` 10,576 行

- `androidMain` 9,836 行

- `jvmMain` 3,610 行

- `iosMain` 3,219 行

- `appleMain`、`nativeMain`、`skikoMain` 加起来 3,077 行

也就是说， 22.3% 的平台代码里，三分之一强是 TV 变体。

把 TV 那套整个摘掉，共用率从 77.7% 抬到 84.5%，平台只剩 15.5%。这个数字说明一件事：它做的不只是「三端」，实际是「四端」。 TV 是单独一条支线，有自己的 UI 模块和独立编译图。

UI 层也一样。`app/shared` 下面十几个 ui 开头的模块，加 `video-player` 一个，一共 148,527 行，共用 74.1%。去掉 TV 变体是 88.8%。

最能说明问题的是 `ui-exploration`，首页那个「最高热度 / 新番时间表 / 继续观看」的探索区。它的 `androidMain` 里只有一个文件，十行，内容是空的 `package` 声明。

这个页面的 UI，一行 Android 代码都没写。

![77.7% 的代码三端共用：commonMain 248,817 行对平台侧 71,598 行](/images/animeko/fig2.png)

## 分叉只切到最底下一层

全仓 130 个 `expect` 声明， 359 个 `actual` 实现，另外 26 个 `actual typealias`。 actual 是 expect 的两点七倍，因为一份 `jvm` 或 `native` 的 actual 能同时覆盖好几个 target。

值得看的是它切在哪儿。

弹幕那种东西，要按字号算文字宽度、再画成位图贴上去。它没有把整个弹幕系统按平台写两份，只切「文字布局结果转位图」这一个函数：`createDanmakuImageBitmap`。 Android 那份用 `Bitmap.createBitmap`， Skiko 那份用 `Surface.makeRasterN32Premul`。

上层的轨道排布、浮动与固定弹幕的调度、防重叠，全部在 `commonMain` 共享。

`BackHandler` 同理。 Android 直接 `actual typealias` 到 Jetpack 那个实现， Skiko 上自己手写二十七行。

切得越靠下，能共享的越多。这条听着像常识，真到项目里经常反着做：先按平台切 Activity、切 ViewController，切完就没救了。

## 79 个模块，构建脚本平均七十行

模块多了最容易烂的地方，是每个 `build.gradle.kts` 各写一套配置。

它没有。仓库里有个 `build-logic`，九个约定插件，全仓应用了 83 次（`ani.kmp-compose` 38 次、`ani.kmp-library` 25 次、`ani.jvm-library` 9 次）。

结果是 79 个模块的构建脚本，平均 70 行，中位数 37 行，百分之五十七在 40 行以内。

![79 个模块的构建脚本体量：平均 70 行、中位数 37 行](/images/animeko/fig3.png)

插件里有几个值得抄的细节：自定义了四层 hierarchy template，用 `withType(KotlinBasePlugin)` 做类型钩子，写了六处 `mustRunAfter` 修 Compose resources 的生成竞态，仓库层面开 `FAIL_ON_PROJECT_REPOS`，不许模块自己加仓库。

## 编译一次要多久

我在本机真跑了， M4， Gradle 9.3.1。

`:app:android:assembleDebug` 冷构建 9 分 47 秒， 1,314 个任务里 1,173 个真执行。同状态再跑一遍 1 分 18 秒。什么都不改 1 秒。改了 `ui-foundation` 一行， 7 秒。

产物是 `default` 和 `tv` 两个 flavor，各自 arm64 和 universal 两个包，四个 APK， 77.66 MB 和 79.82 MB。

TV 那条支线在打包这一步又露了一次脸：一次 `assembleDebug` 出来四个包，一半是 TV 的。

![Android 侧编译耗时与产物：冷构建 9 分 47 秒，四个 APK](/images/animeko/fig4.png)

## 拆模块不等于拆编译时间

这里有个反直觉的数字。

按任务耗时排，第二慢的是 `app-lang` 的 `compileAndroidMain`， 14.98 秒，只比第一名 `app-data` 的 15.58 秒慢一点。

`app-lang` 是什么？纯语言文件，没有第三方依赖，全仓只有三处引用它。它构建脚本里还写着一条注释：拆出来是为了让项目编译更快。

它慢不是因为自己大，是因为被 `app-platform`、`ui-foundation`、`app-data` 三个模块都用 `api` 引出去了。上游一动它就得重编，它一重编，下游全等。

拆模块省的是「改 A 不用重编 B」，省不了「A 被所有人依赖所以 A 每次最先跑」。

讲模块化的文章大多只讲前一半。

## 播放器怎么塞进三个平台

`VideoPlayer` 对外只有一个函数，`@Composable expect fun VideoPlayer(player: MediampPlayer, modifier: Modifier)`。

三个平台各一个 actual。 Android 里是 `ExoPlayerMediampPlayer` 包一层 SurfaceView，还挂了 libass 做字幕；桌面是 mpv， macOS Intel 上退到 VLC； iOS 走 AVKit，通过 `UIKitView` 桥一层 Swift。

有意思的是 `mediamp` 这一整套播放抽象不在这个仓库里。它是独立项目， Apache 2.0，本仓库只按 Maven 坐标引，本地调试时才用 `includeBuild` 换成源码。

弹幕和播放器也不是硬依赖。`VideoScaffold` 里留了个参数 `danmakuHost: @Composable BoxScope.() -> Unit = {}`，谁想往播放器上叠东西，从外面塞进去。所以 `video-player` 只依赖 `danmaku-api`，不依赖 `danmaku-ui`。

一个 slot 参数，把两个子系统解开了。

## 它还写了三十份文档

这节我最意外，也最该抄。

`docs/contributing/` 下面 30 份 markdown， 3,195 行。架构、代码风格、媒体框架、弹幕、播放埋点、 TV 焦点、图片验证码、测试规范，每样都有专门文档，里面带类级代码地图和调用流程。

`AGENTS.md` 里还给了 AI 写代码的规矩：注释只描述当前设计和约束，不许写「改为…」「不再…」这种开发过程叙述；截图证据不许进仓库，一律传 GitHub attachment 再贴链接；验证 UI 优先写可复用的 Compose 测试，而不是驱动真窗口。

一个两万星的项目把「怎么给 AI 定规矩」也写进仓库，这件事本身比代码结构更有信息量。

## 没拿到的两件事

桌面端的编译耗时我没拿到。仓库要求 `jvm.toolchain.vendor=jetbrains`，因为桌面端用 JCEF 做内嵌浏览器。

我机器上只有 Android Studio 自带的 JBR 25，没有 21 版。换成 Amazon Corretto 21 之后，`compileKotlinDesktop` 直接报 `Unresolved reference 'jetbrains.cef'`。

iOS 的 framework 链接也没跑通。不是项目的问题，是我这台机器的 Xcode 27.0 里 `IDESimulatorFoundation` 相关插件坏了，`xcodebuild -showBuildSettings` 退出码 70。 Kotlin 那段是编过的，`compileKotlinIosSimulatorArm64` 44 秒成功。

所以上面所有数字都在 Android 侧和源码侧，桌面和 iOS 的运行开销我一个字都不能说。

## 我的判断

Compose Multiplatform 能不能撑商业项目，这两年一直有人问。这个仓库给的答案不是「能」，是「撑到三十二万行生产代码，代价是两成二的平台代码，加一套约定插件，加三十份文档」。

那 22% 才是真成本，里面三分之一还是 TV 变体。想让共用率再往上走，前提是你愿意像它那样，把平台差异一路压到 `Bitmap.createBitmap` 这种原子操作上。

多数项目卡住不是因为技术不支持，是没人愿意承认 TV、车机、桌面窗口这些「多出来的形态」也要单独算一笔账。

你手上那个多端项目，平台目录占多少行？超过三成，那套「一套代码跑多端」的说法基本只剩口号了。