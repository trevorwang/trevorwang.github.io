---
title: "AI 写 Flutter，能信几分？"
date: 2026-12-14T08:22:45+08:00
draft: false
categories: ["公众号"]
tags: ["Flutter", "AI", "Benchmark"]
summary: "Flutter 官方的 Flutter Bench 测的不是框架性能，是 AI 写 Flutter 的能力：14 个任务、1500+ 次运行，状态管理 96% 通过，Firebase 登录 0%；本机照着评分口径复现了布局溢出那一块。"
cover:
    image: "/images/flutter-bench/cover.png"
    alt: "AI 写 Flutter，能信几分？"
    relative: false
---

Flutter 官方 12 月 10 日放出一个叫 Flutter Bench 的东西。多数中文转述把它当成「框架性能跑分」，一句带过。翻开一看完全不是——它测的是 AI 编程 agent 用 Flutter 和 Dart 写应用的能力。

榜单第一页有组数字挺扎人：加个状态管理，96% 的运行能过；而 Firebase 登录、Firebase 存储上传、把 Android 应用适配成 Material 和 Cupertino 两套规范，一起挂了 0%。

![14 个任务的通过率](/images/flutter-bench/fig1.png)

## 它到底在测什么

官方原话是「measures how effectively AI coding agents and models create applications using Flutter and Dart」。评测对象是 agent + 模型这一对组合，不是 Flutter 引擎。

规模：14 个任务，22 个 agent 与模型的组合，每个任务跑 5 次，合计 1500 多次评分运行。跑分环境固定为 Flutter 3.50.0-0.1.pre、Dart 3.14.0-315.1.beta。执行靠 Harbor（一个容器化 agent 评测框架），算力在 Kaggle 上。

评分口径是两块加权：Outcome 占 65%，问的是「应用能不能编译、跑起来、测试过、满足功能和视觉要求」；Quality 占 35%，跑 `dart analyze` 严格档、DCM（Dart Code Metrics）查死代码和 Widget 复杂度、再看代码结构和惯用写法。

数据集、评分脚本、参考解全部闭源，理由写得很直白：公开了模型会拿去训练，分数就不代表能力了。公开的只有方法论、任务清单和高层描述。

## 同一个榜单，三种读法

![三种读法](/images/flutter-bench/fig2.png)

榜首那一行的 Result Score 是 94.4%。同一行的 Pass@5 只有 64.3%——14 个任务里过了 9 个；Pass^5 更狠，42.9%，只有 6 个任务是五次全过。一个任务只要有一次没到满分 Outcome，就不算通过，Quality 分再高也不救。

官方自己写了另一句话：前五名之间分差约 1 分，和单个组合重复跑自己的波动差不多。所以「谁第一」这件事没有信息量，有信息量的是成本——最低的 GPT-6 Luna 一次全跑 0.45 美元，最高的 Fable 5.2 顶配 476 美元，差一千倍。

推论也跟着出来了：提高推理档位通常不加分。Claude Sonnet 5.5 拉到 max 多拿约 3 分，成本近 10 倍；Fable 5.2 在 max 档反而比 high 分低，钱花了 4 倍。

## 这 14 个任务，分成三档

第一档是基本解决的：状态管理 96%、从零建一个健身 App 78%、补单元/Widget/集成测试 78%、路由与深链 75%、修布局溢出 66%。

第二档摇摆：本地化 54%、本地存储 47%。这两件事看着简单，模型的通过率却掉到一半以下，原因是细节多——日期格式、复数、持久化的边界条件。

第三档几乎不行：加 Web 支持 14%、对接 REST API 11%、安全存 token 1%，以及四项 0% ——Material/Cupertino 适配、Cloud Run 上的 Genkit 端点、Firebase 登录、Firebase 存储上传。

值得盯一下那四个 0% 的均分：84、85、86、86。分数上它们只比榜首低 10 分，通过率上是零。差别在于「每一项功能要求都满足」这件事——差一个边界条件，整轮判否。

官方在洞察页里还记了一条：大约每 10 次尝试里有 4 次会新增 lint 问题，主要是没用到的代码和 `EdgeInsets` 这类写法。代码能跑，活干完了，但 Quality 那 35% 会扣。

## 在本机照着它的口径跑了一遍

![本机复现的记录](/images/flutter-bench/fig3.png)

官方数据集拿不到，所以「跑一遍官方 bench」这件事本身做不了。能做的是把它评分口径里可复现的那一小块搬下来，挑榜单通过率 66% 的「修布局溢出」这一类动手。

这台机器是 Flutter 3.41.4、Dart 3.11.1。造一个 320 宽的窄屏，横排三张 160 宽固定宽度的券卡——必然溢出。写一个 widget test，把视口设成 320×568，断言 `takeException()` 为 null，也就是官方 Outcome 里「跑起来不报错」的最小版本：

```
Actual: FlutterError:<A RenderFlex overflowed by 192 pixels on the right.>
```

第一次跑 4.72 秒失败，溢出 192 像素。

然后把 `Row` 换成 `Wrap`，这是 agent 最常给的修法。再跑一次，通过，1.43 秒。

接着测 Quality 那一档：`flutter analyze --fatal-infos`，0 issue，5.0 秒。人为加一行没用到的 `import 'dart:math';` 再跑，进程直接 exit 1，报 `unused_import`——这就是那 35% 的扣分机制，静态分析里 warning 级别的问题一律当失败。

官方点名的那把尺子 DCM 也试了：`dart pub global activate dcm`，换了干净的 pub cache 重试一次，两次都卡在同一个地方——依赖树里的 `realm_dart` 在当前 Dart 上编译不过，`ByteBuffer` 不能赋给 `Uint8List`。装不上就是装不上，没有绕过。

所以这一节能给到的证据边界很清楚：**编译、跑测试、静态分析这三件事，本机能自己验；golden 参考图、DCM 全套、LLM rubric 打分和人工校准，本机复现不了。** 官方那套是 5 次 × 14 任务 × Kaggle 容器，不是一个人一台机器能复刻的。

## 这些数字能怎么用

按任务分档去分工，比按总分去挑模型靠谱：

内循环的活可以放手——改 UI、接状态管理、加路由、补测试，这几项通过率都在 66% 以上。但放手的代价是必须跑测试，因为「能做」和「每次都做对」在这份数据里差了二十多个百分点。

接外部服务、跨平台适配这两类，让它先干、边界自己收。Firebase 那几项 0% 不是模型不会写调用代码，而是没把所有要求凑齐：游客购物车在注册后要保留、结账页要拦住未登录、错误路径要处理——少一条就整轮失败。

不要为了「更聪明」多付钱。同一份榜单里，成本差一千倍，分数差 10 分，而 10 分里还有一半是重复跑的波动。

最后一句话留给 Pass^5：一个能一次过的 agent，和一个五次全过的 agent，在这份榜单上差了 21 个百分点。审阅自己代码的时候，标准应该照后者来。

## 边界

榜单环境是 Flutter 3.50.0-0.1.pre，本机是 3.41.4（stable 已到 3.50.3，12 月 10 日发布）。跨了 9 个版本，本机复现的那几条只能说明口径可用，不能拿来跟榜单数字对比。

22 个组合里，本机只试了手边能跑的一套；没有 API 预算把 14 个任务全跑一遍，也没有第二台设备做对比。

四类 0% 的任务，只在阅读层面确认了失败原因（要求没凑齐），没有本机复现任何一条——Firebase 和 Cloud Run 都要真账号真项目。
