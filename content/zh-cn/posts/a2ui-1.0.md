---
title: "A2UI 1.0 跑通了，Compose 还在 alpha02"
date: 2026-11-28T08:15:10+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "Compose", "A2UI"]
summary: "A2UI 1.0 协议在本机跑通三个场景，但 pub 上写着 0.5.0、`pub add` 只给到 0.4.0，Jetpack Compose 侧只有 1.0.0-alpha01 和 alpha02——到处都说 1.0，指的是四个不同的东西。"
cover:
    image: "/images/a2ui-1.0/cover.png"
    alt: "A2UI 1.0 跑通了，Compose 还在 alpha02"
    relative: false
---

A2UI 1.0 我在本机跑通了，三个场景：渲染、拦非法嵌套、一个界面混两个 catalog。但你要在 Android 原生上用，现在还没有稳定版可装。三件事先摆出来，都是会卡住人的那种：

- **Flutter 侧能跑，包却不是你看到的那版**：pub 上写着 0.5.0，我这台机器 `pub add` 之后拿到的是 0.4.0，一句话都不报
- **guardrail 是真拦**：我故意把 Column 塞进一个只许 Text 的按钮，客户端返回 `UNALLOWED_CHILD`，整条消息作废
- **Jetpack Compose 只有两个 alpha**：Google Maven 上能下到的就是 1.0.0-alpha01 和 alpha02，官方博客说的 0.9.1 那是另一条线

先把版本坐标说清楚，这套东西最容易看晕。

## 都说 1.0，指的是四个不同的东西

A2UI 1.0 是**协议**的版本，2026-11-11 由 Google 发布，加了三样：双向函数调用、元数据扩展、无障碍支持。

包是另一套号。`a2ui_flutter` 11-17 才发 0.4.0，11-23 又发 0.5.0，后者把最低 Flutter 从 3.38 拉到 3.47。`a2ui_core` 到了 0.9.0，但你装不上，因为 0.4.0 的 flutter 包只拉得到 0.8.0。

![同一份 A2UI 1.0，四条不一样的线](/images/a2ui-1.0/fig2.png)

我这台机器 Flutter 3.41.4、Dart 3.11.1。`flutter pub add a2ui_flutter` 跑完，lock 文件里躺的是 0.4.0 和 0.8.0，终端只告诉你「Changed 24 dependencies」。想明确要 0.5.0，才会撞出真正的报错：

> Because a2ui_vercheck depends on a2ui_flutter >=0.5.0 which requires SDK version >=3.13.0 <4.0.0, version solving failed.

这条对读者不是小事。你照着 pub.dev 首页的版本号写进依赖，可能一路静默降级，然后对着 0.5.0 的文档调 0.4.0 的 API。

## 一条消息渲染出一张卡

0.4.0 的接口和 Google 那篇博客里的写法基本对得上。一个 `MessageProcessor` 收消息，一个 `A2uiSurface` 画界面：

```dart
final processor = MessageProcessor<ComponentImplementation>(
  catalogs: [basicCatalog()],
);
processor.processMessagesWithErrors([
  {
    'version': '1.0',
    'createSurface': {
      'surfaceId': 'order',
      'catalogId': BasicCatalog.v1_0Id,
      'components': [ /* 组件树 */ ],
      'dataModel': {'order': {'sol': '3 枚'}},
    },
  },
]);
```

1.0 允许在 `createSurface` 里一次把组件和数据都带上。0.9 要发三条（`createSurface`、`updateComponents`、`updateDataModel`），现在合成了第一条消息。

![A 段：一条消息渲染出来的卡片](/images/a2ui-1.0/fig-a.png)

图里 A 段就是上面这段消息跑出来的：标题、绑到 `/order/sol` 的副标题、一个按钮。`processMessagesWithErrors` 返回空列表，没有错误。

这里有个小坑：basic catalog 的组件全是 Material 控件，surface 必须放在 `MaterialApp` 里、外层给一个 `Scaffold`，否则你只会看到一片灰。

## 把 Column 塞进按钮，客户端直接拒

Catalog 以前只管「有哪些组件能用」，1.0 加了 `allowedParents` 和 `allowedChildren`，可以限制谁能套谁。我写了个 `MyButton`，只许 Row/Column 当父级，只许 Text 当子级，然后故意喂一个 Column 进去。

![B 段：`UNALLOWED_CHILD`，surface 没被创建](/images/a2ui-1.0/fig-b.png)

返回的是这两行里的第一行：

> UNALLOWED_CHILD · Container 'btn' (MyButton) cannot contain child 'box' (Column). Allowed children: ['Text'].

surface 没被创建，界面那一块显示「整条消息被拒」。也就是说校验发生在构建 Widget 之前，不会出现半截坏界面。

这条约束值不值得开，看场景。它挡的是模型把手头所有组件凑一堆的冲动，`DataTable` 塞进按钮那种。但**它只保护 UI 结构**：这个按钮点下去能不能退款、能不能看别人的病历，Catalog 管不了，那还是服务端的事。

还有一层代价：整条消息被拒等于一次完整的重发。我做这个实验时只发了一条，所以 surface 直接不存在；真实应用里你得准备好「被拒之后让 agent 重来」这条路，不然用户看到的是空白。

## 一个界面，两个 catalog

0.9 里一个 surface 只能挂一个 catalog，业务团队想加自定义图表，得先把基础组件和业务组件手动合成一份。1.0 允许同时注册多个，组件上用 `@catalogId` 指到自己的来源。

我注册了 basic catalog 加自己那个 `MyButton`，然后在一个 surface 里混排。图里 C 段：上面是 basic catalog 的 Text，下面是自定义的 MyButton，`errors=0`。

![C 段：一个 surface 里混排两套 catalog](/images/a2ui-1.0/fig-c.png)

这条对团队分工有用：基础组件一份、业务卡片一份、图表一份，各自发版。但要记住一句话，自定义组件在每个渲染端都得各实现一遍，光有 catalog 变不出 Android 和 iOS 的原生控件。

## Express 省了多少

模型不用吐 wire JSON，Express 是紧凑写法，`$/path = value` 加嵌套的构造调用，服务端再编译回标准消息。官方在 54 个样本、`gemini-3.8-flash`、`temperature=0` 下测的中位数：

- 输入 token 10,980 → 6,000，少 45.4%
- 代码输出 token 807 → 297，少 63.2%
- 一次通过 53/54，两种格式一样

我自己也数了一遍。拿官方文档里那对同源例子（Card 套 Column 套两个 Text 加一个 Button），Express 去缩进去空行 219 字符，wire JSON 用最紧的写法 823 字符，差 73.4%。

![Express 219 字符，wire JSON 823](/images/a2ui-1.0/fig3.png)

官方博客写的是 46%，他们那份例子是五个组件，我这份六个，所以比例不同。方向一致，量级也一致。

这条的边界得说清：Express 是**模型侧**的格式，wire 上跑的还是 JSON，客户端一行不用改。它省的是 token 和首屏时间，不是渲染性能。

## 什么时候别用它

不是所有界面都值得生成。登录、设置、导航、固定表单这些，结构本来就不会变，改成让模型每次重画一遍，收益是负的。

只有 Android 一端的项目，现在别把生成式 UI 排进这个季度的计划。Jetpack Compose 的渲染器还没有稳定版，1.0.0-alpha02 是 10 月 21 日的东西，官方自己也说 1.0 还在路上。Flutter 这边包在动，Compose 那边得等版本。

需要严格审计的业务也别急着上。Catalog 挡的是结构，业务规则、权限、金额计算都还在你自己的代码里，生成式界面只解决「长什么样」，不解决「能不能做」。

真正合适的是那种界面结构随问题变的地方：一次性的分析卡、跨几份数据的对照、审批和下一步操作。官方那个餐饮例子里，用户问「周六晚宴主人对贝类过敏，菜单要改吗」，答案是给一张只列可替换菜品的卡片，而不是让他自己去筛。

## 那就直说了

A2UI 这套东西现在的位置是：协议稳了，Flutter 的渲染器能用了，Android 原生还差一个稳定版。Kotlin 这边能做的准备不多，catalog 是描述文件，可以提前设计，渲染层等 Compose 发布再动手。

我比较在意的是版本管理这一层。协议 1.0、包 0.4.0、core 0.8.0、Compose alpha02，四个号一起摆出来，读者第一反应应该是「我到底该装哪个」。这种落差不该靠一篇博客里的括弧来消化。

你手上有没有那种「AI 答完还得让用户改一改再确认」的场景？如果有，你打算为它引一套 Flutter，还是等 Compose 稳定版？我倾向前者先做验证、后者再落生产，但这条我自己也还没定。
