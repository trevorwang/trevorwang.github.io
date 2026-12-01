---
title: "JetBrains raised prices 9%, then said its team would get smaller"
date: 2026-12-02T06:45:42+08:00
draft: false
categories: ["WeChat"]
tags: ["JetBrains", "Kotlin", "Pricing"]
summary: "13 subscriptions all landed between 8.7% and 10.1%, and the lock-in window closes on 2027-02-01. One day later, the company said it would shrink."
cover:
    image: "/images/jb-dec/cover.png"
    alt: "JetBrains raised prices 9%, then said its team would get smaller"
    relative: false
---

November 30 and December 1 at JetBrains were two messages pointing in opposite directions. First the subscription prices went up roughly 9%. The next day came a Voluntary Departure and Support Programme, described in its own words as a smaller team overall.

I read both announcements and the pricing page. Three numbers are worth keeping:

- **13 subscriptions went up, all between 8.7% and 10.1%**. All Products Pack moves from $979 to $1,069
- **The individual three-year ladder moved with them**: first year 299 to 325, third year onwards 179 to 195, or $63 more across three years
- **The lock-in window closes on February 1, 2027**, and renewing early holds today's price for up to three years

## The percentage is mine, the page only gives two columns

The price increase post carries no percentage. It says the change varies by currency and points you at the pricing page. So I pulled the two columns that page shows side by side and did the arithmetic.

![13 subscriptions, every one between 8.7% and 10.1%](/images/jb-dec/fig1.png)

The most expensive tier, All Products Pack, goes from $979 to $1,069 for commercial use per user per year, a $90 difference. The cheapest, WebStorm, goes from $199 to $219, only $20 more, yet that is the highest percentage in the lineup at 10.1%.

The pattern is cheap products rising faster, expensive ones rising slower, everything pressed around 9%. That distribution does not look like product-line decisions. It looks like one proportional adjustment.

## Individual plans are a ladder, and all three rungs moved

Individual subscriptions step down over the years: the first year costs the most, the third year onwards the least. This round lifted all three rungs together.

![Not a flat cut: the whole ladder moved up](/images/jb-dec/fig2.png)

All Products Pack across three years goes from $717 to $780, $63 more. IDEA Ultimate goes from $477 to $525, $48 more.

For an individual that is not fatal, but it stacks on top of the separate question of whether to pay for AI features. The JetBrains AI credits bundled with All Products Pack are 20 per 30 days on commercial plans and 10 on individual ones.

## On locking in, the announcement is unusually precise

One sentence deserves pulling out: buy or renew before February 1, 2027 and today's price applies. Individual and commercial subscriptions can be renewed up to three years ahead.

The mechanics matter. When you renew early, the new term starts on the day you renew, and any unused time on the current subscription is credited against the price. The official example: renew for three years with four months left, those four months are credited, and the subscription runs three years from the renewal date.

There is also a timing detail worth noticing. Five days before the price increase, on November 25, JetBrains ran a Black Friday deal at 40% off new subscriptions and upgrades. Promote first, raise prices second: the same customer sees two opposite price signals within two weeks.

So if you know you will use the tools for three more years, renewing now pushes the 9% back three years. If you spend half your year in some other editor, the arithmetic does not work out.

## The letter the next day, what it says and what it does not

The December 1 post, titled JetBrains at 26, is signed by Kirill Skrygan. Its core is one idea: AI is changing how software is built and what customers need, so there will be a smaller team overall, with people moved between initiatives.

The commitments are specific: keep developing the IDEs, keep building JetBrains Air, keep investing in Kotlin, honour existing customer agreements, and keep shipping security fixes in line with product support policies.

![Four announcements in five days](/images/jb-dec/fig3.png)

Note the qualifier on that last one: in line with product support policies. That is standard legal phrasing. It means products being wound down still finish their published support window and do not get cut short by a reorganisation, and that is all it means.

## Promising investment is not promising no layoffs

The post contains no headcount figure, and I could not find a verifiable primary number anywhere else, so this article does not state a scale.

What the words themselves support is: "a smaller team overall" is a direction, and "continue to invest in Kotlin" is a product commitment. The two are not contradictory. Plenty of companies in a contraction concentrate resources on fewer lines.

To judge what a company is betting on, do not read the wording. Look at what it shipped the same day.

## What shipped the same day was Air

On December 1 the Air mobile app went live on iOS and Android, free.

It is not positioned as reading code on a phone. It is positioned as making a call while you are away from the desk. The scenario in the post is literal: an agent stops to wait for approval on a command, or offers a set of options, and you tap on your phone. Phone and IDE share the same session.

![Free, with the gates written into version numbers and plan types](/images/jb-dec/fig4.png)

The gates are numerous: IDE 2026.3 or later, Air plugin 263.7307.330 or later, Remote Control enabled, iOS 17 or Android 8 and up, no tablets and no landscape mode for now.

The hardest one involves Claude. Anthropic does not allow its subscriptions inside third-party chats, so Air can only run Claude Pro or Max in terminal mode, and terminal-mode agents do not appear on the phone. To steer Claude from your phone you need an API key or JetBrains AI.

## One day later, Kotlin delivered something checkable

On December 2 Compose Multiplatform 1.13.0 shipped, adding AppCDS and AOT support on desktop, which changes cold start and how desktop builds are distributed.

That is the first verifiable evidence for the promise to keep investing in Kotlin, and it carries more weight than any statement. Though it landed one day after the letter, the timing reads like a release already on the calendar rather than a reassurance issued under pressure.

## Three things to do

If you pay for a subscription and are not switching tools soon, renew before February 1, 2027 and hold today's price. Ten minutes of work against 9%.

If you were already undecided about renewing, do not let the lock-in window force the decision. Nine percent is not the deciding number. The real variable is how much of what you do in the IDE the agent has taken over.

If you write Kotlin or Kotlin Multiplatform, the letter contains an explicit commitment, so the near term is fine. What to watch is next year's release cadence. A company that means it speaks in version numbers, not blog posts.

## Last thing

Raise prices, let people go, ship a free new app: three moves pointing in different directions, compressed into two days. Put together, that is the strategy. Shift cost to customers, concentrate people on the agent line, use a free entry point to win developers.

In that reading, the prices and the products are stated in the announcements. The strategy sentence is my judgement. If you disagree, say so: is JetBrains contracting, or changing lanes?
