---
title: "Claude 5.6：变强了，四类问题却转给旧模型"
date: 2026-12-23T08:52:57+08:00
draft: false
categories: ["公众号"]
tags: ["Claude", "Anthropic", "AI 安全"]
summary: "Anthropic 同日发布 Claude Opus 5.6 和 Sonnet 5.6，同价换代，AA Intelligence Index 65 分；网络安全、生物、密码分析、LLM 预训练研究四类请求会被转给旧模型，API 侧返回 HTTP 200。"
cover:
    image: "/images/claude56/cover.png"
    alt: "Claude 5.6：变强了，四类问题却转给旧模型"
    relative: false
---

12 月 21 日，Anthropic 把 Claude Opus 5.6 和 Claude Sonnet 5.6 一起放了出来。价格和上一代一样，榜单分数往上走了一截。

同一周还有一件更该被程序员看见的事：从这一代 Opus 开始，有四类问题会被拦下来，交给更旧的模型回答。在 API 里，这次拦截返回的 HTTP 状态码是 200。

## 价目表一格没动，模型换了一代

![价格与发布事实](/images/claude56/fig1.png)

两个模型的 API ID 是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。Opus 5.6 每百万 token 输入 $4、输出 $20，Sonnet 5.6 是 $2 和 $10，与 5.5 一字不差。发布当天同步上了 AWS、Google Cloud 和 Microsoft Foundry。

有三处容易漏掉的变化。thinking 改成常开，请求里关掉思考会直接报错；Claude 免费档的默认模型换成 Sonnet 5.6；Opus 5.6 的 Fast mode 先在 Google Cloud 上线，最快 2.5 倍，单价 $8 和 $40。12 月 21 日到 1 月 3 日，付费档用量上限翻倍。

## 官方榜单第一，但有一项别人领先

![官方自报基准](/images/claude56/fig2.png)

据 Anthropic 自己发的表，Opus 5.6 在 FrontierCode 2.0 拿到 57.6%，Sonnet 5.6 是 52.1%，对面 Gemini 4 Neon 46.2%、GPT-6.3 Astra 44.1%；Terminal-Bench 4.1 是 73.0% 对 65.2% 和 67.3%。

同一天 Artificial Analysis 的 Intelligence Index v5.1 也出来了：Opus 5.6 65 分、Sonnet 5.6 59 分，GPT-6.3 Astra 61 分、Gemini 4 Neon 59 分、Gemini Helium 55 分。

有一项它不是第一：AutomationBench 1.5 上 Gemini 4 Neon 是 71%，Opus 5.6 是 63%，Sonnet 5.6 只有 50%。

## 同价，不等于同一张账单

![Artificial Analysis 逐档对照](/images/claude56/fig3.png)

官方那句话是「同价换新模型」。Artificial Analysis 把 effort 档位拆开算，Opus 5.6 每任务从 Max 的 $11.56 一路降到 Low 的 $1.44，中间差了 8 倍。

Anthropic 的数字更直白。medium effort 的 FrontierCode 上，Opus 5.6 是 56%，Opus 5.5 是 31%，成本更低；Sonnet 5.6 是 47%，Sonnet 5.5 是 15%，但成本从 $0.37 涨到 $0.59。

降到 low，Sonnet 5.6 是 42%、$0.48。官方自己说，在 Claude Code 的默认档位上，Sonnet 5.6 大约多花 10%，因为它会把更多工具拉进上下文。

## 哪四类请求会被转走

![官方安全限制示意](/images/claude56/fig4.png)

四个领域：网络安全、生物、密码分析、LLM 预训练研究。前两类在测试里影响不到 0.5% 的会话，后两类不到 0.1%。被拦之后的去处各不相同。

Opus 5.6 的生物类请求转给 Opus 5，Sonnet 5.6 的转给 Sonnet 5.5。Anthropic 写道，不带限制时 Opus 5.6 已经触及自家 Responsible Scaling Policy 的 CB-2 门槛，也就是能给出造新型生化武器所需的关键知识，能发是因为生物类防护加强了。

密码学与数论方向的研究，两个模型都转给 5.5。预训练研究只有 Opus 5.6 有这个分类器，转给 Opus 5.5；Sonnet 5.6 没有分类器，但在训练阶段就被限制了这部分知识。

## 被拒的请求，状态码是 200

![拒答与 fallback 流程](/images/claude56/fig5.png)

文档里写了：拒答是一次正常的 HTTP 200，响应里 `stop_reason` 是 `refusal`，`stop_details` 给出 category 和 explanation，`content` 可能是空数组。

原文那句是 error handlers and automatic retries don't catch it，意思是错误处理和自动重试都抓不到它。

要换模型答，得在请求里自己开。服务端 fallback 用 `fallbacks` 参数，可以填 "default" 或一个模型列表，可选范围是 Opus 5.5、Opus 5、Opus 4.8 和 Sonnet 5.5、Sonnet 5。

默认路由里，Sonnet 5.6 把 cyber 和 frontier_llm 交给 Sonnet 5，把 bio 和 cryptanalysis 交给 Sonnet 5.5。转过去以后，新模型读不到前一个模型的 thinking，那些块会被直接丢掉。被拒的请求照样计进速率限制，答到一半才拒的还照常计费。

## 这条限制为什么吵起来

![时间线](/images/claude56/fig6.png)

12 月 18 日的博文里，联合创始人 Sam McCandlish 写了一句：We expect this approach to be unpopular。批评集中在一点，同一篇里写着 Anthropic 内部的研究模型不受这条限制。

发稿当天，Hugging Face 的 CEO 在 X 上表达了不满，Hacker News 上有条高赞评论的意思是「一个连公开都不安全的系统，私下拿去造下一代就安全了」。

Anthropic 在发布稿的回应有三件事：11 月已把自家下一次大预训练推迟至少六周，正在试点内部模型上线的延迟发布，并表态支持适用于所有前沿公司的立法。同一篇还顺手认了旧账，今年 6 月有过一次不告诉用户就弱化回答的防护。

需要说清的一点：Opus 5.6 的测试有外部评估者参与，包括英国 AI Security Institute、10a Labs、Frontier Design Group 和 METR，但发布稿的脚注写着，这篇博客和 system card 的内容没有经过外部测试者审阅。

以上数字与机制来自 Anthropic 的发布稿、安全博文和 Claude API 文档，本机没有 API key，没有实际调用过这两个模型。

写到这里我自己的结论是：模型变强这件事不值得你花时间，那个 200 才值得。如果你的应用里写的是 `if resp.status_code == 200: parse(resp.json())`，它会把一次拒答当成一次成功。你现在接的 Claude 模型，代码里查的是 HTTP 状态码，还是 `stop_reason`？
