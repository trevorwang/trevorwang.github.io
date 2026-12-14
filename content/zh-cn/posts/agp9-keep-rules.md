---
title: "AGP 9 的 keep 规则：类留下了，构造器没了"
date: 2026-11-27T07:33:58+08:00
draft: false
categories: ["公众号"]
tags: ["Android", "R8", "AGP"]
summary: "AGP 9.0 起，keep 一个类不再连默认构造器一起 keep。15 KB 的探针 App 升到 9.5.3，release 照常打出来，dex 里那个类的构造器没了。"
cover:
    image: "/images/agp9-keep-rules/cover.png"
    alt: "AGP 9 的 keep 规则：类留下了，构造器没了"
    relative: false
---

我在本机搭了个 15 KB 的探针 App，升到 Android Gradle Plugin 9.5.3，release 包照常打出来，dex 里那个类的构造函数没了。

先把话说明白：这台机 `adb devices` 是空的，没有模拟器。我能看到的是 dex 反编译出来只剩 `MainActivity` 的构造器，另一条证据是 `usage.txt` 里明明白白记着 `public void <init>()` 被删掉了。运行期那句 `NoSuchMethodException` 是从这两条推出来的，不是我眼睛看到的堆栈。

触发它的规则只有一行，而且是我写过上百遍的那种：

```
-keep class com.demo.lib.ReflectTarget
```

类保住了，名字没被混淆，`greet()` 被删属于正常收缩。消失的是那个默认构造函数。从 Android Gradle Plugin 9.0 起，「keep 一个类」不再意味着「连它的默认构造函数一起 keep」。

## 9.0 一次翻了三个开关

据 Google 2026 年 11 月 26 日更新的 release notes，有一张表把三个 Gradle 属性的默认值从 `false` 翻成了 `true`。原文对第一条是这么写的：

> Allows R8 to keep less by not implicitly keeping the default constructor when a class is kept. That is, `-keep class A` no longer implies `-keep class A { <init>(); }`

第三条管的是库作者：consumer keep 文件里再出现 `-dontoptimize`、`-dontobfuscate` 这类全局开关，发布库的阶段直接算失败。官方文档中提到，这是为了别让一个库拖住整个 App 的优化。

第二条更干脆，`getDefaultProguardFile()` 只认 `proguard-android-optimize.txt`，老的那份直接不认了。

三条是一个思路：R8 该优化的地方别再被人挡住。代价是过去那些「保住了但没保全」的规则，现在会露出原形。

顺带说个新写法。AGP 9.3 起 release 段可以只写 `optimization { enable = true }`，代码和资源收缩一起打开，默认的 `proguard-android-optimize.txt` 自动带上。

自定义规则按约定放进 `src/release/keepRules/` 目录，后缀用 `.keep`。我的探针就是这么写的，比过去那串 `isMinifyEnabled` 加 `proguardFiles` 干净。

## 我拿一个 App 加一个库试了一遍

工程两个模块。`:lib` 里一个 `ReflectTarget` 类，`:app` 用非常量类名去反射它：`Class.forName("com.demo.lib." + "Reflect" + 后缀)`，后缀从运行期取。这样 R8 的静态分析看不到目标是谁，只有 keep 规则能救。

三组对照，每组都真打了 release 包，再拿 `dexdump` 数方法：

![三组对照：A 组 dex 里少一个构造器](/images/agp9-keep-rules/fig1.png)

那张表把结论说完了。A 组少的就是那一个构造函数，B 组把开关关回去立刻回来，C 组不动开关、只把规则写全，结果和 B 一模一样。

修法的成本是二十四个字节，APK 只大了 0.15%。代价不对等的部分在这里：少写这半句，release 里靠反射 `newInstance()` 的那条路就断，而 debug 包永远不炸。

## `usage.txt` 会直接告诉你删了什么

AGP 把 R8 的删除记录落在 `app/build/outputs/mapping/release/usage.txt`。A 组那次，`ReflectTarget` 名下三行：

![usage.txt 里被删的三行成员](/images/agp9-keep-rules/fig2.png)

`name` 和 `greet()` 被删我不意外，反射只碰构造。第三行才是新的。升级完如果 release 有莫名其妙的崩溃，先翻这个文件，比猜哪条规则漏了快得多。

同一个目录下还有 `configuration.txt`，是 R8 实际吃进去的全量配置，你自己那几条规则在第几行、来自哪个文件，它都标了来源。官方文档表示，这两份产物就是排查的起点。这两份产物不看，等于闭着眼搬 R8 的开关。

## 同一份规则，demo 里不崩

我第一版探针写完是好的。规则也是这行，构建也过，dex 里构造器还在。我差点以为这条新规是唬人的。

差别在类名。第一版写的是 `Class.forName("com.demo.lib.ReflectTarget")`，字面量常量；R8 的常量字符串反射分析直接认出了目标，替你把这个类连构造函数一起保住了。把类名改成运行期拼出来的，构造器当场消失。

这件事比新规本身更值得记。你在最小 demo 里验证「规则够用」，八成验的是 R8 的分析能力，不是规则。线上那个类名是从配置、注解、或者服务端下发的字符串拼出来的，R8 看不见，剩下的只有你写的那行规则。

![常量类名与运行期类名的对照](/images/agp9-keep-rules/fig3.png)

## 剩下两条，一条硬失败一条装哑巴

`getDefaultProguardFile("proguard-android.txt")` 现在是构建期直接报错，原文我抄下来：

> `getDefaultProguardFile('proguard-android.txt')` is no longer supported since it includes `-dontoptimize`, which prevents R8 from performing many optimizations.

这条好办，报错摆在脸上，改一个字符串就完事。

consumer 规则那条要分两种情形，我两种都试了。

同仓库的源码依赖，`:lib` 的 `consumer-rules.pro` 里写 `-dontoptimize`，构建停在 `:lib:exportReleaseConsumerProguardFiles`，报错说得很清楚：这条全局选项不该出现在 consumer 配置里。

换成预编译的 jar（我手打了一个，`META-INF/proguard/rules.pro` 里塞同样的 `-dontoptimize`），构建通过，控制台一个字都不提。它只在 `configuration.txt` 里留了一行注释：`# REMOVED CONSUMER RULE: -dontoptimize`。

前者逼你当场改，后者把规则悄悄摘掉。你依赖的某个三方库如果还在 consumer 里塞全局开关，你手上什么提示都没有，只是那个库的 keep 规则不再生效了。

![源码依赖硬失败，预编译依赖静默丢弃](/images/agp9-keep-rules/fig4.png)

## 升级前值得做的三件事

第一件，把仓库里所有 `-keep class X` 扫一遍，凡是这个类会被反射创建、或者被反序列化创建的，补上 `{ <init>(); }`。懒一点的做法是直接在规则后面补成员列表，别留裸的类名。

第二件，跑一次 release，然后翻 `usage.txt`。看有没有你预期该在的成员躺在删除清单里。这一份比任何静态检查都准，它就是 R8 的账本。

第三件，库作者那边自查 `consumer-rules.pro` 有没有 `-dontoptimize`、`-dontobfuscate`、`-dontshrink`。有就挪到 app 模块，或者换成窄规则。

官方还放了个 `r8-analyzer` 的 skill，用 `android skills add r8-analyzer` 装上能扫出过宽和冗余的规则。我这次没用，规则太少了没得扫。

## 那就直说了

这条新规本身没什么可抱怨的，`-keep class A` 顺手保住一个可能根本没人用的构造函数，本来就是在替编译器做决定。它现在把这个决定还给你，代价是过去那些「刚好能跑」的配置要重新审一遍，而审的时候没有编译器提醒你。

我唯一不满的是第三条的处理方式。源码依赖硬失败、预编译依赖装哑巴，同一个错误两种态度，中间的落差全靠 `configuration.txt` 里那行注释兜着。有几个团队会去翻那一行。

倒是想问一句：你上一次动 `proguard-rules.pro` 是什么时候？如果是升级 AGP 或者线上崩了才动，那这批新规大概会以一种不太舒服的方式找上你。你的项目里 keep 规则是集中在 app 一处，还是每个 library 模块各带一份？我的建议是往后者走，规则跟着代码走，出问题的时候你至少知道去哪找。
