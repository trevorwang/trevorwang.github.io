---
title: "Gemini Helium: Same Price, One Tier Lower by Default"
date: 2026-12-21T08:30:00+08:00
draft: false
categories: ["WeChat"]
tags: ["Gemini", "Google", "AI models"]
summary: "Gemini Helium costs the same as Hydrogen. The headline 40% cut in output tokens compares Helium's default HIGH tier with Hydrogen's top XHIGH tier; on Artificial Analysis both score 50 there, and at the same xhigh tier Helium is actually 5% more expensive per task."
cover:
    image: "/images/gemini-helium/cover.png"
    alt: "Gemini Helium: same price, one tier lower by default"
    relative: false
---

Google shipped Gemini 4 Hydrogen on November 12 and Gemini Helium on December 18. Thirty-six days apart, and the bigger change is in the name: the number is gone. The five core models in the docs now read Helium, Neon, Hydrogen, Carbon, Argon, a run of element names.

The loudest line in the launch post is not "stronger." It is that Helium matches Hydrogen's top intelligence score at its default thinking setting while using over 40% fewer output tokens.

Forty percent fewer output tokens sounds like a model that went on a diet. Put the launch blog, the Google Cloud model page and the Artificial Analysis comparison side by side, and the savings come from somewhere less obvious.

![Helium and Hydrogen share a price](/images/gemini-helium/fig1.png)

## First, the price list: not a single number moved

Helium is $1.50 per million input tokens and $7.50 per million output tokens, with a cache read at $0.075 and a cache write at $1.875. Those are the same three numbers Hydrogen carried when it launched a month earlier.

Above it, Neon sits at $3.00 / $15.00, and Carbon is $4.00 / $20.00 from December 1. Helium stays in the cheap slot. No increase, no cut.

The one difference is regional: the Global endpoint charges $1.50 while the non-global endpoint charges $1.65, ten percent more.

Same price, forty percent fewer tokens, therefore forty percent less cost. That holds only if the comparison is between the same tier.

## Which tier is that 40% measured against?

The official wording:

> At its default thinking setting, it matches Hydrogen's top intelligence score while using over 40% fewer output tokens.

The keywords are *default* and *top*. The Google Cloud docs lay the tiers out: Helium has five, MINIMAL, LOW, MEDIUM, HIGH and XHIGH, with HIGH as the default. Hydrogen has four, defaulting to HIGH as well, with no MINIMAL.

In plain words: Helium's default HIGH matches Hydrogen's highest XHIGH, and then saves 40% of the tokens. One tier apart.

![Artificial Analysis comparison page](/images/gemini-helium/fig2.png)

Artificial Analysis's v5.1 table gives the per-tier numbers. Helium at HIGH scores 50 and Hydrogen at XHIGH scores 50, so the official claim holds up on a third-party leaderboard. At the same tier, Helium's XHIGH is 55 against Hydrogen's XHIGH at 50; HIGH is 50 against 47; MEDIUM is 40 against 36.

Now look at the same table's cost per task and the story flips. On the xhigh row, Helium costs $3.80 and Hydrogen $3.61, so Helium is actually 5% more expensive. At HIGH it is $2.28 against $2.17, at MEDIUM $0.91 against $0.90.

The saving is not that the same tier gets cheaper. It is that you can stop a tier lower: at LOW, Helium is $0.21 against Hydrogen's $0.41, half the price, and the added MINIMAL tier lands at $0.15. Time per task separates too: 11.2 minutes against 13.8 at xhigh, with output speed at 246 tokens per second against 203.

The API followed along. Helium brings MINIMAL back, which Google pitches as the place to move latency-sensitive routing, classification and summarisation off 3.x Flash. The 20% to 30% cost reduction is explicitly measured at the medium tier in internal live-coding tests.

## The 1M context is one pool shared by three

![1M token budget bar](/images/gemini-helium/fig3.png)

The launch post says "1 million-token context." The spec table says 1,048,576 tokens combined, and the three things being combined are input, thinking and output.

A single request is capped at 65,536 output tokens, streaming or not. To go longer you turn on long decodes, which lifts the ceiling to 1,048,576 minus the input. Output pricing includes thinking tokens, so thinking is billed at $7.50 as well.

Caching has its own threshold: a shared prefix gets an automatic 95% discount from 4,096 tokens, and durable caching is on by default. A cache read at $0.075 per million is 100 times cheaper than fresh output at $7.50. Explicit caching is not supported, so projects that manage cache keys by hand have a change to make here.

## The 4 left the names, not the model IDs

![Model IDs and thinking tiers](/images/gemini-helium/fig4.png)

9to5Google wrote on launch day that Google dropped the "4" generation number from model names as part of a unified naming scheme. Open the Google Cloud model docs and the names are indeed element names. The model ID column is another matter: only Helium is `gemini-helium`.

The rest are still `gemini-4-hydrogen`, `gemini-4-neon` and `gemini-4-carbon`. Anyone who hardcoded an ID has one place to check this time; the docs' upgrade guidance points at exactly that move, from `gemini-4-hydrogen` or Gemini 3.x Flash.

Two usage notes: MINIMAL is API-only and absent from Google Antigravity, and passing `thinking_budget` returns HTTP 400 (INVALID_ARGUMENT). You have to set `thinking_level`.

## Two pages, two sentences on the same day

![Availability](/images/gemini-helium/fig5.png)

The launch blog's headline reads "Gemini Helium, available to everyone today" and lists the Gemini API, AI Studio, Antigravity, the Gemini app and Gemini for business, plus Pro and Ultra subscribers in AI Mode in Google Search.

A footnote on the Google Cloud model page says something else: Gemini Helium is offered to verified enterprise customers in select regions. Scroll to the specs table and the supported API regions are global and us; eu is marked as unsupported, while Hydrogen and Neon both cover eu.

Neither page is wrong; they are describing different doors. The consumer and AI Studio side is open. On Google Cloud it requires enterprise verification and has not reached the EU yet.

## When not to switch

If the project is on the EU endpoint, needs explicit caching, or wants image or audio generation, the Gemini Live API or tuning from this model, the docs point at Hydrogen or Neon. Helium's documentation lists all of those as cases to pick another model.

If the goal is simply cheaper patches, refactors and batch jobs, Helium's lever is where you set thinking: HIGH or below. The default tier ties Hydrogen's top tier at 50 points and adds a MINIMAL tier at $0.15 per task. Rename the model and leave it on xhigh, and that row still costs 5% more.

Which thinking tier is your agent on right now: the SDK default of HIGH, or an explicit xhigh you pinned yourself?

References:

- Google blog, "Gemini Helium: fast AI for high-volume workloads", December 18, 2026
- Google Cloud, "Developer's guide to Gemini Helium"
- Google Cloud, "Gemini Helium" model page
- Artificial Analysis, Gemini Helium vs Gemini 4 Hydrogen
- 9to5Google, "Google announces Gemini Helium to replace one-month-old Hydrogen"
