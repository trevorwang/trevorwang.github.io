---
title: "AGP 9.5 没加功能，先抬 Gradle 底线"
date: 2026-11-27T07:57:40+08:00
draft: false
categories: ["公众号"]
tags: ["Android", "Gradle", "AGP"]
summary: "AGP 9.5.0 没加新功能，代价是 Gradle 从 9.3 跳到 9.6。手头那个跑四端的 KMP 工程只改三个数、一行代码没动就编过了。"
cover:
    image: "/images/agp-95/cover.png"
    alt: "AGP 9.5 没加功能，先抬 Gradle 底线"
    relative: false
---

我拿手头那个跑四端的 KMP 工程试了一次升级。改三个数，编译一路通过，代码一行没动。

但中间有一步差点让我以为下载的 Gradle 被人动过手脚。这件事比版本本身更值得记下来。

先交代这版到底给了什么。我翻官方那一页，从头到尾只有三节：兼容性、一个实验特性、修掉的问题。标题写的是 Android Gradle plugin 9.5.0，括号里标着 October 2026。

那个实验特性叫自动化备份恢复测试，默认关着，要手动开一个开关才生效。剩下能看的，全在修 bug 那一列。

## 门槛其实不在 AGP 身上

真正会卡住人的是兼容表。我把它抄下来：

![AGP 9.5 官方兼容门槛对照：Gradle 最低 9.6.0，最高支持 API 37](/images/agp-95/fig1.png)

也就是说，升一个 AGP 的小版本，Gradle 要从 9.3 一口气跳到 9.6。我的工程原本停在 9.3.1，这一步跨了三个小版本。

Gradle 9.6 自己也有账要算。它的发布说明里写着，文件型 journal 的 IO 负载做了优化，低 IOPS 存储上收益明显，这类存储多半出现在云里的 CI runner 上。配置缓存和命令行输出也各有改进。对本地机器上单人开发来说，这些改动很难量出差别，我在下面的实测里也确实没量出来。

## 三行配置，没有代码改动

改动全部落在两个文件里。

`gradle/libs.versions.toml` 里把 agp 从 9.1.1 改成 9.5.3。`gradle/wrapper/gradle-wrapper.properties` 里把发行版换成 `gradle-9.6.0-bin.zip`。

第三处在同一个文件，是最容易漏的，下一节单独说。

Kotlin 2.4.0 和 Compose Multiplatform 1.11.1 我都没动，让它们和新的 AGP 直接对撞，结果编译通过，四端配置没有一行需要改。

这个工程不大，一百零八个 Kotlin 文件、八千七百多行，其中八千五百行在 shared 模块里，androidApp 那层只有四十七行。所以下面的耗时数字只能说明一件事：升级没有让构建变慢。

关掉构建缓存、每次强制重跑全部任务，各跑三遍取中位数：升级前是 5 秒，升级后 4.5 秒。这点差别在噪声范围里，我不打算把它写成性能提升。

产物有一点变化。同样是 debug 包、同样源码、同样参数，升级前 18,460 KB，升级后 18,620 KB，大了 160 KB，涨幅不到一个百分点。这个数我只报，不解释，因为没拆开对比包内结构。

![升级前后对照：构建耗时中位数 5s 降到 4.5s，debug APK 从 18,460 KB 涨到 18,620 KB](/images/agp-95/fig2.png)

## 那个校验值，差点让我以为包被人换了

第一次升级，我把发行版地址换掉就跑了。wrapper 当场拒绝启动：

> Verification of Gradle distribution failed!
> Your Gradle distribution may have been tampered with.

![wrapper 校验失败的原始输出，以及我去官方页面核对到的 9.6.0 真值](/images/agp-95/fig3.png)

看到 tampered 这个词，第一反应是代理出问题。我这台机器下 Gradle 走 Clash，中间任何一环都能改字节。

我去 gradle.org 的校验值页面核了一手，9.6.0 那个 Binary-only ZIP 的官方 sha256 就是 `bbaeb2fe…`，和我下载到的完全一致。

所以文件是干净的，问题在工程自己：`distributionSha256Sum` 这行还钉着 9.3.1 的旧值，我改了地址没改校验值，wrapper 只好把这次正常的升级当成篡改。

修法是把官方页面上的新值抄进那一行。这里值得留意的是报错本身很唬人，一个写死的常量就能让你怀疑整条下载链路，而真相只是地址和校验值没一起改。

## 真正值钱的是修掉的那几个

这是我看完整个页面之后的感受。功能栏空着，修 bug 那一列反倒有硬货，我挑几条和日常最相关的：

![AGP 9.5 修掉的几个问题：desugar 毁混淆映射、KMP 拉不到 AndroidX 源码等](/images/agp-95/fig4.png)

> l8DexDesugarLib destroys the obfuscation mapping: reads the full ~366 MB mapping.txt and rewrites it as a 25-byte "# L8 Desugaring Mapping…"

这条影响所有开了 desugaring 又开了混淆的工程。366 MB 的映射表被重写成 25 字节，等于混淆记录全丢，线上崩溃栈还原不出原方法名，而且构建不报错。

> KMP AndroidX sources are not downloaded without a separate non-KMP module

这条对 KMP 工程最直接。没有单独的非 KMP 模块时，AndroidX 的源码拉不下来，跳进去看实现只看到反编译产物。

还有两条：`ANDROID_PREFS_ROOT` 环境变量删掉之后依然会阻塞构建；用 JDK 25 的时候 `generateReleaseRFile` 会报警。这两条我都没复现，只是把官方原文抄在笔记里。

还有一个细节挺能说明文档和制品库的差速。页面里的修 bug 清单只列到 9.5.1，而 Maven 那边已经有 9.5.0、9.5.1、9.5.2、9.5.3 四个正式版。也就是说文档页面落后于可以安装的东西，9.5.2 和 9.5.3 修了什么，官方没写。

## 这版到底要不要升上来

这一版没有任何理由让你主动升。它不给你新能力，只是把你往下推了一段路。

但拖着不升的代价正在涨。Gradle 9.6、API 37、Build Tools 36、JDK 17，这四条是硬门槛，等到哪天你要用某个只支持 37 的库，或者 CI 镜像换了 JDK，这道门就会一次全压过来。

我的选择是先升完、放着不动，因为改三行、跑一次构建、验证通过的窗口期很便宜，等到被卡住的时候再动，成本会高得多。

留个问题：你现在这个工程的 wrapper 里，`distributionSha256Sum` 那行是钉着的还是空的？钉着的，升级时记得三处一起改，否则下次卡在 tampered 那里，你也会先怀疑网络。
