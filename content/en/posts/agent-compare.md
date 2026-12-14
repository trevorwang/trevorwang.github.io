---
title: "Same Agent, Spring Ships 101 Fewer Jars Than Koog"
date: 2026-12-04T08:17:32+08:00
draft: false
categories: ["WeChat"]
tags: ["Kotlin", "Spring", "Koog"]
summary: "One agent graph, two frameworks: Spring 42 jars / 19.9 MB against Koog 143 jars / 36.4 MB, graph build 37 ms vs 163 ms, graph run 0.15 ms vs 1.10 ms, peak RSS 84 MB vs 107 MB. What the extra 101 packages buy, measured here."
cover:
    image: "/images/agent-compare/cover.png"
    alt: "Same Agent, Spring Ships 101 Fewer Jars Than Koog"
    relative: false
---

On December 3, Spring and JetBrains published at the same time: Spring AI Agent, inspired by Koog, to incubate for a few months and then fold into Spring AI 3.0 (planned for May 2027).

In its December 3, 2026 announcement, the Spring team wrote that the two frameworks share design principles and that Spring AI Agent "draws inspiration from the best parts of Koog's design". JetBrains' post the same day said Spring owns the core and they own the Kotlin experience.

None of that I can verify. Something else I can: what the same agent costs to write twice, once per framework.

Four numbers first:

- **Dependencies**: Spring 42 jars / 19.9 MB, Koog 143 jars / 36.4 MB
- **Graph build**: Spring 37 ms, Koog 163 ms
- **Graph run**: 0.15 ms per run for Spring at steady state, 1.10 ms for Koog
- **Memory**: peak RSS 84 MB vs 107 MB

## One three-node graph, both actually run

The business case is an order pipeline: an LLM parses the user input, a pure function does the money math, an LLM writes the copy. Three nodes, two model calls, no network, each framework's own mock.

![Three nodes, two ways to write them](/images/agent-compare/fig1.png)

On the left, Koog declares nodes in a strategy DSL and then connects the edges; on the right, Spring chains the whole thing with `Graph.sequence()`. Both compiled locally and produced the same result: `Order A-1: 398 yuan, confirmed`.

I picked that business case on purpose: it has both model calls and pure logic, so framework overhead and business overhead can be separated. Swap in a plain LLM chat loop and the mocks flatten the difference, which makes the measurement worthless.

Environment: JDK 21.0.13.1, Gradle 9.9.2, Kotlin 2.4.21. Koog is 1.4.0 from Central; Spring AI Agent's 0.8.0 is on Central too, but the numbers here come from a main branch build I compiled myself, 0.8.1-SNAPSHOT — worth stating up front.

## The dependency gap is more than three times

This is the number I least expected. Same business code, `runtimeClasspath` resolved:

![42 jars against 143 jars](/images/agent-compare/fig2.png)

Of the hundred-odd extras, OpenTelemetry accounts for 9, kotlinx and the kotlin family for 21, plus a row of vendor-specific model clients.

Nobody wrote it badly; the design goals differ. Koog wants a dozen-plus models working out of the box and full observability out of the box, so it declares the whole bundle as `implementation`; Spring delegates model integration to the Spring AI BOM and keeps itself thin.

For those of us connecting one vendor, the second is friendlier; for someone who wants to swap models without touching code, the first saves work.

## Expensive to build and fast to run are two different things

Three independent runs, process wall clock 0.15 to 0.22 seconds vs 0.25 to 0.26 seconds.

![Startup, graph build, graph run, itemized](/images/agent-compare/fig3.png)

It only makes sense itemized: Koog spends 163 ms building the graph and the agent, Spring spends 37 ms.

Running inverts it. Twenty consecutive runs, averaged: Spring 0.15 ms each, Koog 1.10 ms each, seven times apart. The 36 ms in the first run is Koog's cold start after warmup, and spread across 20 runs it vanishes.

So the choice depends on the shape. A command-line tool that runs once and exits favors Spring; a long-lived service that builds once and runs ten thousand times does not care about Koog's 163 ms entry fee.

That also explains the line count, 30 lines against 45. Koog's extra 15 lines are almost entirely type conversion.

`nodeLLMRequest()` returns `Message.Assistant` rather than `String`, so every edge needs a manual `transformed { it.plainText() }` to unwrap it. Spring does the same job with `transform { it.text ?: "" }`, and the chained form is tighter.

Put another way: Koog writes type safety into the edges of the graph and pays in boilerplate; Spring flattens the conversion into the chain and pays with generic inference that often needs explicit type arguments.

## Two places I fell over on the Spring side

First: `Graph.sequence()` type inference does not resolve in Kotlin, so `transform` needs an explicit type parameter, and without it the compiler reports `Cannot infer type for type parameter 'R'` all the way down.

Second: `AssistantMessage.getText()` is a platform type as far as Kotlin is concerned, `it.text` is `String?`, and using it as `String` fails on a return type mismatch. You have to write `it.text ?: ""`.

Neither is a bug. Both are the standard friction of a Java-first API meeting Kotlin. Koog is Kotlin-native and does not have this problem — and smoothing exactly that over is JetBrains' role in the arrangement, stated plainly: Spring owns the core, JetBrains owns the Kotlin DSL and the documentation.

## The trade-off, in one picture

![Design trade-offs on both sides](/images/agent-compare/fig4.png)

How the graph is written, where the mocks sit, how thick the dependencies are — behind all of it is one thing: Koog is JetBrains' native framework for the Kotlin ecosystem, Spring AI Agent is the Spring ecosystem reaching toward agents.

Both run the entire graph with no network and no API key, which matters for CI and says both teams put their test support in the right place.

But the mock mechanisms differ, and that changes how you write tests. Koog's `getMockExecutor` matches answers by request content — you can write "if it contains 'parse', return A", and reordering nodes does not matter. Spring's `ScriptedChatModel` queues replies in call order, and reordering breaks the test.

For people writing unit tests, content matching is easier; for people running fixed regression scripts, ordering is more controllable. Neither is better. They are two testing philosophies.

## Partnership or surrender? Does Koog still have a future

A few days ago I wrote about JetBrains' voluntary departure program: a smaller team, a narrower product line. The day Spring AI Agent shipped, the Kotlin crowd split in two. One camp says this is a partnership, JetBrains does design, Spring does engineering; the other says this is surrender, handing the firstborn over to be raised elsewhere.

Both camps can find the sentence they want in the announcement, so only facts count.

Three things the announcement does confirm: the core is developed and maintained by the Spring team; JetBrains' contribution is explicitly the Kotlin DSL and documentation; the merge into Spring AI 3.0 is planned for May 2027.

Koog itself has not stopped. Per Maven Central metadata, 1.4.0 was published on 2026-11-28; the last commit in the repository was on December 1, bumping to Kotlin 2.4.21, and the development branch is still merging PRs. Both facts hold at once, which leaves one reading: not surrender, but handing over the design and keeping the implementation.

"Partnership" is too optimistic, because JetBrains owns only the DSL and the docs in it, not the core technology. "Surrender" is too pessimistic, because 1.4.0 just shipped and PRs are still merging. The accurate phrase is **a partnership with an exit**.

The real risk is not in the code but in the cadence. A company cutting staff while maintaining two agent framework lines has a prioritization question only next year's version numbers can answer.

## Which one you should pick

Already on Spring Boot, need agents, do not want another worldview: Spring AI Agent, weight and stack both match.

Pure Kotlin, or cross-platform: Koog is smoother, without the Java-first friction, at the cost of thick dependencies.

If all you need is one more step in an existing service — call a model once, parse some JSON — both frameworks are overkill. `ChatClient` or a hand-written loop is enough.

## Boundaries

This measures framework overhead, not model latency: both sides use mocks, with no real API calls. In production a model round trip is usually hundreds of milliseconds to a few seconds, which would drown the hundred-millisecond differences here.

But dependency size, peak memory and graph construction cost do not change when you swap in a real model, and those are the conclusion.

The engineering is two side-by-side Gradle projects laid out as companion samples, and `gradle depList` in each reproduces the dependency numbers.

If you already have a version wired to a real model, send me the time-to-first-token on both sides and I will add a comparison with real round trips.
