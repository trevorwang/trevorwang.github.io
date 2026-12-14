---
title: "JetBrains 放弃 Koog 了？"
date: 2026-12-04T08:29:22+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "Koog", "Spring"]
summary: "JetBrains 12 月 3 日的公告确认 Koog 不再加新功能：v1 保持开源、至少一年不破坏兼容，2027 年 Q1 给迁移用的 agent skills。"
cover:
    image: "/images/koog-giveup/cover.png"
    alt: "JetBrains 放弃 Koog 了？"
    relative: false
---

12 月 3 日，JetBrains 在 Kotlin 博客上发了第二篇公告，标题很客气：**What Spring AI Agent Means for Koog Users**。第八段里有这么一句：

> Since Spring AI Agent covers the same core use cases directly inside the Spring ecosystem, Koog won't receive new features going forward.

Koog 不再加新功能了。

## 先把三篇公告按时间摆开

这不是一条孤立的新闻，是三篇公告连成的线。

![从战略合作到不再加新功能](/images/koog-giveup/fig6.png)

2025 年 5 月，JetBrains 和 Spring 宣布战略合作，目标是让 Kotlin 成为 Spring 一等公民。2026 年 12 月 3 日，Spring AI Agent 发布，Spring 管核心、JetBrains 管 Kotlin DSL 与文档。同一天，JetBrains 自己发了「Koog 不再加新功能」。

三篇公告里最值钱的一句，是那句解释动机的：

> Most teams running Koog in production today use Spring.

多数跑 Koog 的团队本来就在 Spring 里。这才是整件事的钥匙。JetBrains 不是把亲儿子送人，是承认自己养的框架，用户都长在别人的地面上。

## 说「放弃」不准确，但说「合作」也不准确

官方用词是 strategic collaboration，两边都在强调 type safety、fault tolerance 这些共同的设计原则。Vadim Briliantov（原 Koog 技术负责人）的引语里说得很清楚：Spring 生态是这类框架的自然归宿，因为你的 Spring 应用里已经装着数据、集成和业务逻辑。

但代价写在另一篇公告里：

- Koog v1 保持开源、Apache 2.0、留在 Maven Central
- 至少一年内稳定模块不破坏兼容（这是 2026 年 5 月 Koog 1.0 的承诺）
- 存量项目不用着急迁移，只是**不会再有新功能**
- 2027 年 Q1，JetBrains 发布迁移 agent skills，用来自动化这次过渡

所以准确的说法是：**Koog 进维护模式，能力搬进 Spring**。核心团队的人去了别处，代码留着，功能停摆。

## 那个依赖体积对比，是错的

网上已经有现成的说法：Spring 42 个 jar、19.9 MB，Koog 143 个 jar、36.4 MB，于是得出「Spring 更轻」的结论。

这个数字没意义。去翻 Maven Central 的实际坐标就明白了：

![596 个坐标对 11 个坐标](/images/koog-giveup/fig5.png)

`ai.koog` 下 596 个 artifact 目录，其中 435 个带 `-android`、`-iosarm64`、`-js`、`-wasm-js`、`-linuxx64` 这类后缀。这不是「依赖臃肿」，是 Kotlin Multiplatform 把同一份代码编到各端的必然结果。

Spring AI Agent 那边 11 个模块，**一个跨端坐标都没有**。它是纯 JVM 的东西。

所以 143 对 42 只能证明一件事：那个统计只在 JVM 单端做了。拿跨端框架的 JVM 切片去比单端框架，然后说它「重」，这个结论站不住。

## 真正该问的是：这方面的投入谁在出

框架的生死不看体积，看谁往里投人和时间。把三篇公告摊开，投入的走向很清楚：

**Spring 接走了核心。** Spring AI Agent 由 Spring 团队开发维护，计划 2027 年 5 月并入 Spring AI 3.0。Broadcom 的 OSS 研发总监 Michael Minella 亲自站台。这是有人在出工程的信号。

**JetBrains 的投入转向 Kotlin 体验。** 公告里写的是 Kotlin DSL、Kotlin 扩展、专门文档，以及 2027 Q1 的迁移工具。这是人在出，但出的是语言层，不是框架核心。

**KMP 和 Android 用户被明确告知没有替代品。** 公告原文：

> We don't have a direct replacement yet, and few mature agent libraries run purely from shared KMP code today.

JetBrains 给出的路径全部是绕的：服务端跑 Spring AI Agent，客户端走 HTTP 或 MCP；纯 Android 用 Google 的 ADK for Kotlin；通过平台 SDK 用 RunAnywhere、Firebase AI Logic、LiteRT-LM、ML Kit；本地模型用刚冒头的 Llamatik。

这份清单本身就是答案：**在 Agent 这块，KMP 暂时没有 JetBrains 的一等支持了。**

## 对三类人的实际影响

**跑在 Spring 上的 Koog 用户**：暂时什么都不用做，2027 年 Q1 拿迁移 skill 迁。Koog 的概念能带过去，但「这是一个新库，不是改了名字的 Koog」，agent 层要重写一部分。

**Ktor 用户**：JetBrains 推荐 LangChain4j 做简单 agent，LangGraph4j 做图编排，或者 Google ADK。Ktor 团队当前的焦点是框架本身的性能和安全，不是 AI。

**KMP / Android 用户**：这是最疼的一类。选了 Koog 正是因为它能在 shared code 里跑，现在这个理由没了。官方的建议是等服务端方案，或者换平台 SDK，中间的共享层是空的。

## 还有救吗

如果「救」指 Koog 继续加功能，那没救，官方写死了。

如果「救」指存量代码还能跑，那有救：v1 保持 Apache 2.0、留在 Central、一年不破坏兼容。

真正该问的是另一个问题：Kotlin 生态还有没有一个由 JetBrains 亲自维护、能跨端的 Agent 框架？现在是**没有**。JetBrains 把这块让给了 Spring，自己退到语言和文档那一层，而 KMP 那边是空白，只留了一份「你试试这些第三方」的清单。

## 边界

这篇的判断基于三篇官方公告（JetBrains 两篇、Spring 一篇）和 Maven Central 的坐标统计，时间是 2026 年 12 月 3 日至 4 日。

JetBrains 在公告末尾留了问卷和 Slack 频道，说会根据反馈决定后续投入方向。也就是说这份清单可能会变，尤其是 KMP 那一条。在 KMP 上用着 Koog 的人，去填那份问卷比在评论区骂有用。

依赖体积这个角度，以后别再拿来比这两个框架了。要问的是投入：谁在出人、出时间，钱和时间往哪儿走。
