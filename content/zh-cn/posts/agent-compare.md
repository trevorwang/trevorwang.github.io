---
title: "同一个 Agent，Spring 比 Koog 少 101 个包"
date: 2026-12-04T08:17:32+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "Spring", "Koog"]
summary: "同一个 agent 图：Spring 42 个 jar / 19.9 MB，Koog 143 个 jar / 36.4 MB；建图 37 毫秒对 163 毫秒，跑图 0.15 毫秒对 1.10 毫秒，RSS 峰值 84 MB 对 107 MB。多出的 101 个包换来了什么，本机实测。"
cover:
    image: "/images/agent-compare/cover.png"
    alt: "同一个 Agent，Spring 比 Koog 少 101 个包"
    relative: false
---

12 月 3 日，Spring 和 JetBrains 同时发文：Spring AI Agent 发布，灵感来自 Koog，孵化几个月后并入 Spring AI 3.0（计划 2027 年 5 月）。

Spring 团队在 2026 年 12 月 3 日的公告里写道，两个框架共享设计原则，Spring AI Agent「draws inspiration from the best parts of Koog's design」。JetBrains 同日的博文则表示，Spring 负责核心、他们负责 Kotlin 体验。

这些表态我没法验证，但我能验证另一件事：同一个 Agent，用两套框架各写一遍，成本差多少。

四个数先说：

- **依赖**：Spring 42 个 jar / 19.9 MB，Koog 143 个 jar / 36.4 MB
- **建图**：Spring 37 毫秒，Koog 163 毫秒
- **跑图**：稳定态 Spring 0.15 毫秒一次，Koog 1.10 毫秒一次
- **内存**：RSS 峰值 84 MB 对 107 MB

## 同一个三节点图，两边都真跑通了

业务是一个订单流水线：LLM 解析用户输入，纯函数算钱，LLM 出文案。三个节点，两次模型调用，不联网，用各自的 mock。

![三节点图，两个框架的写法](/images/agent-compare/fig1.png)

左边 Koog 用 strategy DSL 声明节点再连边，右边 Spring 用 `Graph.sequence()` 一路链下去。两边都在本机编译通过、跑出同一个结果 `订单 A-1 总计 398 元，已确认`。

业务是我特意挑的：它同时有模型调用和纯逻辑，能把「框架开销」和「业务开销」分开看。如果换成纯 LLM 对话，两边的差异会被 mock 抹平，测出来没有意义。

环境是 JDK 21.0.13.1、Gradle 9.9.2、Kotlin 2.4.21。Koog 用 Central 上的 1.4.0；Spring AI Agent 的 0.8.0 也在 Central，但本文数字来自我本地编的 main 分支 0.8.1-SNAPSHOT，这点先说清楚。

## 依赖差了三倍多

这是我最没想到的一个数。同一段业务代码，`runtimeClasspath` 解析出来：

![42 个 jar 对 143 个 jar](/images/agent-compare/fig2.png)

多出来的那一百个里，OpenTelemetry 占 9 个，kotlinx 与 kotlin 系 21 个，还有一排各家模型的 client。

这不是谁写得烂，是设计目标不同：Koog 想开箱接十几种模型、开箱有全套可观测性，于是把全家桶都声明成 `implementation`；Spring 把模型接入交给 Spring AI 的 BOM，自己做得薄。

对我们这种只接一家的使用者，第二种更友好；对想换模型不改代码的人，第一种更省事。

## 建图贵和跑图快，是两回事

三次独立运行，进程墙钟是 0.15 到 0.22 秒对 0.25 到 0.26 秒。

![启动、建图、跑图的分项对比](/images/agent-compare/fig3.png)

分项看才看得懂：Koog 把 163 毫秒花在建图和建 Agent 上，Spring 只花 37 毫秒。

但跑起来是反过来的。连跑 20 次取平均，Spring 每次 0.15 毫秒，Koog 每次 1.10 毫秒，差了七倍。第一次跑那 36 毫秒是 Koog 预热后的冷启动，摊到 20 次里就没影了。

所以选型要看形态：命令行工具跑一次就退出，Spring 更划算；长驻服务建一次图跑一万次，Koog 那 163 毫秒的入场费根本不算钱。

这也解释了代码行数为什么是 30 行对 45 行。Koog 那 15 行的差额基本都在类型转换上。

`nodeLLMRequest()` 返回的是 `Message.Assistant` 而不是 `String`，于是每条边都要 `transformed { it.plainText() }` 手动拆一次。Spring 用 `transform { it.text ?: "" }` 做同一件事，链式写法更紧凑。

换句话说，Koog 把类型安全写进了图的边上，代价是样板；Spring 把转换摊平在链里，代价是泛型推断经常要你手写类型参数。

## 我在 Spring 侧栽了两个跟头

第一个：`Graph.sequence()` 的泛型推断在 Kotlin 里推不出来，`transform` 必须显式写类型参数，否则编译器一路报 `Cannot infer type for type parameter 'R'`。

第二个：`AssistantMessage.getText()` 在 Kotlin 眼里是平台类型，`it.text` 是 `String?`，直接当 `String` 用会报返回类型不匹配，得写 `it.text ?: ""`。

两处都不是 bug，是 Java 优先的 API 遇上 Kotlin 的典型摩擦。Koog 是 Kotlin 原生，没这个麻烦；而补这块体验正是 JetBrains 在这桩合作里的角色，官方写得很直白：Spring 管核心，JetBrains 负责 Kotlin DSL 与文档。

## 两边的取舍，一张图能说完

![两边的设计取舍](/images/agent-compare/fig4.png)

图的写法、mock 的位置、依赖的厚度，背后是同一件事：Koog 是 JetBrains 给 Kotlin 生态做的原生框架，Spring AI Agent 是 Spring 生态往 Agent 方向伸的手。

两边都能在不联网、不填 API Key 的情况下跑完整条图，这一点对 CI 很关键，也说明两家的测试支持都做在了正地方。

但两边的 mock 机制不一样，会直接影响你写测试的方式。Koog 的 `getMockExecutor` 按请求内容匹配答案，你可以写「含『解析』就返回 A」，节点改顺序也不影响；Spring 的 `ScriptedChatModel` 按调用顺序排回复，顺序变了测试就错。

对写单测的人来说，按内容匹配更省心；对跑固定回归脚本的人来说，按顺序更可控。这不是优劣，是两种测试哲学。

## 是合作还是放弃？Koog 还有救吗

前几天那篇写了 JetBrains 的自愿离职计划：团队会更小，产品线会收缩。今天 Spring AI Agent 一发布，Kotlin 圈立刻分成两派：一派说这是合作，JetBrains 出设计、Spring 出工程；另一派说这是放弃，把亲儿子送出去带。

两派都能在公告里找到自己想要的句子，所以只能看事实。

从公告能确认的是三件事：核心由 Spring 团队开发维护；JetBrains 的贡献明确写在 Kotlin DSL 与文档上；计划 2027 年 5 月并入 Spring AI 3.0。

Koog 本身没停。据 Maven Central 的元数据，1.4.0 发布于 2026 年 11 月 28 日；仓库最后一条提交是 12 月 1 日升级到 Kotlin 2.4.21，开发分支仍在合并 PR。这两条事实同时成立，读法就只有一个：不是放弃，是把设计交出去、把实现留下。

说「合作」太乐观，因为 JetBrains 在合作里只负责 DSL 和文档，核心技术不在自己手上；说「放弃」太悲观，因为 1.4.0 刚发、PR 还在合。准确的说法是**一场有退路的合作**。

真正的风险不在代码，在节奏。一家在裁员的公司同时维护两条 Agent 框架线，优先级怎么排，只有明年的版本号能回答。

## 你该选哪个

已经用 Spring Boot、需要 Agent 又不想再引一套世界观，用 Spring AI Agent，重量和技术栈匹配。

纯 Kotlin 或要跨平台，Koog 更顺，没有 Java-first 那层摩擦，代价是依赖厚。

如果只是给现有服务加一个「调一次模型、解析个 JSON」的步骤，两个框架都过头了，`ChatClient` 或者一个手写循环就够。

## 边界

这篇测的是框架开销，不是模型延迟：两边都用 mock，没有真实 API 调用。真实场景里模型往返通常几百毫秒到几秒，会把这里的百毫秒差异淹掉。

但依赖体积、内存峰值、建图成本这三项不会因为换成真模型而改变，它们才是这篇的结论。

想知道这些数字怎么来的：照 Spring AI Agent 和 Koog 各自的官方 sample 各起一个最小影子工程，跑 `gradle depList` 就能对出来。

你手上如果已经有接真模型的版本，把两边的首字延迟发我，我可以补一版带真实往返的对照。
