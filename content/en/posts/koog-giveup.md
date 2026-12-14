---
title: "Did JetBrains Give Up on Koog?"
date: 2026-12-04T08:29:22+08:00
draft: false
categories: ["WeChat"]
tags: ["Kotlin", "Koog", "Spring"]
summary: "JetBrains' December 3 announcement confirms Koog gets no new features: v1 stays open source with at least a year of compatibility, and migration agent skills arrive in Q1 2027."
cover:
    image: "/images/koog-giveup/cover.png"
    alt: "Did JetBrains give up on Koog?"
    relative: false
---

On December 3, JetBrains published a second post on the Kotlin blog with a very courteous title: **What Spring AI Agent Means for Koog Users**. In the eighth paragraph there is this line:

> Since Spring AI Agent covers the same core use cases directly inside the Spring ecosystem, Koog won't receive new features going forward.

Koog is done adding features.

## First, lay the three announcements out on a timeline

This is not an isolated piece of news. It is three announcements forming a line.

![From strategic partnership to no new features](/images/koog-giveup/fig6.png)

May 2025: JetBrains and Spring announced a strategic partnership aimed at making Kotlin a first-class citizen in Spring. December 3, 2026: Spring AI Agent ships, with Spring owning the core and JetBrains owning the Kotlin DSL and the documentation. The same day, JetBrains publishes its own "Koog gets no new features."

The most valuable sentence across all three is the one that explains the motive:

> Most teams running Koog in production today use Spring.

Most teams running Koog were already inside Spring. That is the key to the whole thing. JetBrains did not hand off its favorite child; it admitted that the users of the framework it raised are all standing on someone else's ground.

## "Gave up" is wrong. So is "partnership."

The official language is *strategic collaboration*, and both sides stress shared design principles — type safety, fault tolerance. Vadim Briliantov, formerly Koog's technical lead, puts it plainly in his quote: the Spring ecosystem is the natural home for this class of framework, because your Spring application already holds the data, the integrations and the business logic.

But the price is written into the other announcement:

- Koog v1 stays open source, Apache 2.0, on Maven Central
- Stable modules keep compatibility for at least a year (the commitment from Koog 1.0 in May 2026)
- Existing projects need not rush a migration — they simply **get no new features**
- In Q1 2027, JetBrains will publish migration agent skills to automate the transition

So the accurate framing is this: **Koog goes into maintenance, its capabilities move into Spring.** The core team's people went elsewhere; the code stays; the features stop.

## That dependency-size comparison is wrong

A claim is already circulating: Spring is 42 jars and 19.9 MB, Koog is 143 jars and 36.4 MB, therefore "Spring is lighter."

The number is meaningless. Go look at the actual coordinates on Maven Central:

![596 coordinates against 11](/images/koog-giveup/fig5.png)

Under `ai.koog` there are 596 artifact directories, and 435 of them carry suffixes like `-android`, `-iosarm64`, `-js`, `-wasm-js`, `-linuxx64`. That is not dependency bloat; it is what Kotlin Multiplatform necessarily produces when it compiles the same code for every target.

Spring AI Agent has 11 modules, and **not one of them is a cross-platform coordinate**. It is pure JVM.

So 143 against 42 proves exactly one thing: that measurement was taken on the JVM target alone. Comparing the JVM slice of a multiplatform framework against a single-target framework and then calling the former "heavy" does not survive contact with the evidence.

## The real question is who is paying for the investment

Frameworks do not live or die by size. They live or die by who puts people and time into them. Lay the three announcements side by side and the direction of investment is clear.

**Spring took the core.** Spring AI Agent is developed and maintained by the Spring team, with a plan to fold it into Spring AI 3.0 in May 2027. Michael Minella, director of OSS engineering at Broadcom, showed up personally to endorse it. That is a signal that someone is paying engineers.

**JetBrains redirected its investment toward the Kotlin experience.** The announcement lists the Kotlin DSL, Kotlin extensions, dedicated documentation, and the Q1 2027 migration tooling. People are being spent — but on the language layer, not the framework core.

**KMP and Android users were told, explicitly, that there is no replacement.** From the announcement:

> We don't have a direct replacement yet, and few mature agent libraries run purely from shared KMP code today.

Every path JetBrains offers is a detour: run Spring AI Agent on the server and talk to it over HTTP or MCP; for pure Android, use Google's ADK for Kotlin; go through platform SDKs to RunAnywhere, Firebase AI Logic, LiteRT-LM or ML Kit; for local models, the freshly emerged Llamatik.

That list is itself the answer: **on agents, KMP no longer has first-class JetBrains support.**

## What it actually means for three kinds of users

**Koog users running on Spring**: do nothing for now, and migrate with the skill in Q1 2027. The concepts carry over, but this is a new library, not Koog under a new name — part of the agent layer gets rewritten.

**Ktor users**: JetBrains recommends LangChain4j for simple agents, LangGraph4j for graph orchestration, or Google ADK. The Ktor team's current focus is the framework's own performance and security, not AI.

**KMP / Android users**: this is the group that hurts. They picked Koog precisely because it ran inside shared code, and that reason is now gone. The official advice is to wait for a server-side option or switch to a platform SDK; the shared layer in between is empty.

## Is there anything left to save?

If "save" means Koog keeps shipping features, no. The announcement closes that door in writing.

If "save" means existing code keeps running, yes: v1 stays Apache 2.0, stays on Central, and won't break compatibility for a year.

The real question is a different one: does the Kotlin ecosystem still have an agent framework that JetBrains itself maintains and that runs across targets? Right now the answer is **no**. JetBrains handed that ground to Spring and retreated to the language and documentation layer, and the KMP side is a blank with a list of "try these third parties" attached.

## Boundaries

The judgment here rests on three official announcements (two from JetBrains, one from Spring) and a coordinate count on Maven Central, as of December 3–4, 2026.

At the end of its post JetBrains left a survey and a Slack channel, saying that further investment will be decided by the feedback. Which means the list may change, the KMP line especially. If you are running Koog on KMP, filling out that survey will do more than complaining in the comments.

As for the dependency-size angle: stop using it to compare these two frameworks. The question to ask is investment — who is contributing people, who is contributing time, and where the money and the hours are going.
