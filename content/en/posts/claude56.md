---
title: "Claude 5.6: Stronger, but Four Kinds of Questions Go to an Older Model"
date: 2026-12-23T08:52:57+08:00
draft: false
categories: ["WeChat"]
tags: ["Claude", "Anthropic", "AI safety"]
summary: "Anthropic shipped Claude Opus 5.6 and Sonnet 5.6 at the same prices, with AA Intelligence Index at 65. Four request categories (cyber, biology, cryptanalysis, LLM pretraining research) get handed to older models, and the API returns HTTP 200 for the refusal."
cover:
    image: "/images/claude56/cover.png"
    alt: "Claude 5.6: stronger, but four kinds of questions go to an older model"
    relative: false
---

On December 21, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 together. The prices are identical to the previous generation, and the benchmark scores moved up a step.

The same week brought something programmers should look at more closely: starting with this Opus, four categories of questions get intercepted and handed to an older model. In the API, that interception comes back as HTTP 200.

## The price sheet did not move, the model did

![Price and release facts](/images/claude56/fig1.png)

The API IDs are `claude-opus-5-6` and `claude-sonnet-5-6`. Opus 5.6 costs $4 per million input tokens and $20 for output; Sonnet 5.6 is $2 and $10, word for word the same as 5.5. Both went live the same day on AWS, Google Cloud and Microsoft Foundry.

Three changes are easy to miss. Thinking is now always on, and a request that turns it off returns an error; the Free tier's default model is now Sonnet 5.6; Fast mode for Opus 5.6 launched first on Google Cloud, up to 2.5 times faster at $8 and $40. From December 21 to January 3, paid-tier usage limits are doubled.

## First on Anthropic's own board, except one row

![Benchmarks reported by Anthropic](/images/claude56/fig2.png)

In Anthropic's own table, Opus 5.6 scores 57.6% on FrontierCode 2.0 and Sonnet 5.6 scores 52.1%, against Gemini 4 Neon at 46.2% and GPT-6.3 Astra at 44.1%; on Terminal-Bench 4.1 the numbers are 73.0% versus 65.2% and 67.3%.

Artificial Analysis published its Intelligence Index v5.1 the same day: Opus 5.6 at 65, Sonnet 5.6 at 59, GPT-6.3 Astra at 61, Gemini 4 Neon at 59, Gemini Helium at 55.

One row it does not lead: on AutomationBench 1.5, Gemini 4 Neon is at 71%, Opus 5.6 at 63%, and Sonnet 5.6 at just 50%.

## Same price is not the same bill

![Artificial Analysis, tier by tier](/images/claude56/fig3.png)

Anthropic's line is a new model at the same price. Artificial Analysis split the effort tiers apart and priced per task: Opus 5.6 runs from $11.56 at Max down to $1.44 at Low, a gap of 8 times.

Anthropic's own numbers are blunter. On FrontierCode at medium effort, Opus 5.6 scores 56% against Opus 5.5's 31% at lower cost; Sonnet 5.6 scores 47% against Sonnet 5.5's 15%, but its cost rises from $0.37 to $0.59.

At low effort, Sonnet 5.6 scores 42% at $0.48. Anthropic says itself that at Claude Code's default level Sonnet 5.6 costs about 10% more, because it pulls more tools into context.

## The four request types that get redirected

![Official safeguards diagram](/images/claude56/fig4.png)

Four domains: cybersecurity, biology, cryptanalysis and LLM pretraining research. The first two affect fewer than 0.5% of sessions in testing, the last two fewer than 0.1%. Where a blocked request goes differs by category.

Biology requests on Opus 5.6 go to Opus 5, and on Sonnet 5.6 to Sonnet 5.5. Anthropic says that without safeguards Opus 5.6 already meets its Responsible Scaling Policy's CB-2 threshold, meaning it can supply the knowledge needed to build novel bioweapons; it ships because biological safeguards are stronger.

Research in cryptography and number theory goes to 5.5 on both models. For pretraining research, only Opus 5.6 has the classifier, and it redirects to Opus 5.5; Sonnet 5.6 has no classifier but was restricted on that knowledge during training.

## A refusal that comes back with status 200

![Refusal and fallback flow](/images/claude56/fig5.png)

The docs say it plainly: a refusal is a normal HTTP 200, with `stop_reason` set to `refusal`, `stop_details` giving a category and an explanation, and `content` possibly an empty array.

The documented sentence is "error handlers and automatic retries don't catch it".

To have another model answer, you have to opt in inside the request. Server-side fallback takes a `fallbacks` parameter, either "default" or a list of models drawn from Opus 5.5, Opus 5, Opus 4.8 and Sonnet 5.5, Sonnet 5.

Under default routing, Sonnet 5.6 hands cyber and frontier_llm to Sonnet 5, and bio and cryptanalysis to Sonnet 5.5. Once a request falls back, the new model cannot read the previous model's thinking, and those blocks are dropped. Refusals still count against rate limits, and a refusal that arrives partway is billed as usual.

## Why this limit started a fight

![Timeline](/images/claude56/fig6.png)

In the December 18 post, co-founder Sam McCandlish wrote: "We expect this approach to be unpopular." The criticism centres on one line in the same post: Anthropic's internal research models are not subject to the limit.

On release day, Hugging Face's CEO complained on X, and a top Hacker News comment made the point that a system too unsafe to release publicly is not safe enough to build the next model with in private.

Anthropic's answer in the release post has three parts: in November it pushed its own next major pretraining run back by at least six weeks, it is piloting a delayed release for internal models, and it says it supports legislation covering all frontier companies. The same post also owns up to an old debt: a June change that weakened a response guard without telling users.

One thing worth stating clearly: external evaluators did test Opus 5.6, including the UK AI Security Institute, 10a Labs, Frontier Design Group and METR, but a footnote says this blog post and the system card were not reviewed by any of those testers.

Every number and mechanism above comes from Anthropic's release post, its safety post and the Claude API docs. There is no API key on this machine, so I did not actually call either model.

My own conclusion: the model getting stronger is not what deserves your time; that 200 is. If your app says `if resp.status_code == 200: parse(resp.json())`, it will treat a refusal as a success. The Claude model you use today: does your code check the status code, or `stop_reason`?
