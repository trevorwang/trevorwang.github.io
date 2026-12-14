---
title: "A2UI 1.0 Runs, but the Compose Renderer Is Still on alpha02"
date: 2026-11-28T08:15:10+08:00
draft: false
categories: ["WeChat"]
tags: ["Kotlin", "Compose", "A2UI"]
summary: "A2UI 1.0 ran three scenarios on my machine, yet pub says 0.5.0, `pub add` hands me 0.4.0, and Jetpack Compose has only 1.0.0-alpha01 and alpha02 — four different things all called 1.0."
cover:
    image: "/images/a2ui-1.0/cover.png"
    alt: "A2UI 1.0 Runs, but the Compose Renderer Is Still on alpha02"
    relative: false
---

I got A2UI 1.0 running on this machine across three scenarios: rendering, blocking an illegal child, and two catalogs inside one surface. But if you want it on native Android today, there is no stable release to install. Three things first, and all three will stop you cold:

- **Flutter works, but the package is not the version you see**: pub says 0.5.0; after `pub add` on this machine I got 0.4.0, and nothing complained
- **The guardrail actually blocks**: I dropped a Column inside a button that only allows Text, the client returned `UNALLOWED_CHILD`, and the whole message was rejected
- **Jetpack Compose has exactly two alphas**: what you can actually download from Google Maven is 1.0.0-alpha01 and alpha02; the 0.9.1 in the official blog is a different line

Let me pin the version coordinates down first. This is the part everyone gets lost in.

## Everyone says 1.0, and it means four different things

A2UI 1.0 is the version of the **protocol**, published by Google on 2026-11-11, with three additions: bidirectional function calls, metadata extensions, accessibility support.

Packages run on a separate numbering. `a2ui_flutter` did not ship 0.4.0 until 11-17, then shipped 0.5.0 on 11-23, and the latter raised the Flutter floor from 3.38 to 3.47. `a2ui_core` is at 0.9.0, but you cannot install it, because the 0.4.0 Flutter package only pulls 0.8.0.

![One A2UI 1.0, four different lines](/images/a2ui-1.0/fig2.png)

This machine runs Flutter 3.41.4 and Dart 3.11.1. `flutter pub add a2ui_flutter` finished, the lock file ended up with 0.4.0 and 0.8.0, and the terminal told me only "Changed 24 dependencies". Ask explicitly for 0.5.0 and the real error finally surfaces:

> Because a2ui_vercheck depends on a2ui_flutter >=0.5.0 which requires SDK version >=3.13.0 <4.0.0, version solving failed.

That is not a small thing for a reader. Copy the version number off the pub.dev front page into your dependencies and you can get silently downgraded all the way down, then spend a day calling 0.4.0 APIs against 0.5.0 docs.

## One message renders a card

The 0.4.0 API lines up with what Google's blog post shows. One `MessageProcessor` takes messages, one `A2uiSurface` draws the interface:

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
      'components': [ /* component tree */ ],
      'dataModel': {'order': {'sol': '3 pieces'}},
    },
  },
]);
```

1.0 lets a single `createSurface` carry both components and data. 0.9 needed three messages (`createSurface`, `updateComponents`, `updateDataModel`); now they collapse into the first one.

![Panel A: the card one message renders](/images/a2ui-1.0/fig-a.png)

Panel A is what that message produces: a title, a subtitle bound to `/order/sol`, and a button. `processMessagesWithErrors` returned an empty list — no errors.

One small trap here: every component in the basic catalog is a Material control, so the surface has to sit inside a `MaterialApp` with a `Scaffold` around it, or all you get is a gray slab.

## Put a Column in a button and the client refuses it

Until now a catalog only answered "which components exist". 1.0 adds `allowedParents` and `allowedChildren`, so you can constrain what may wrap what. I wrote a `MyButton` that only allows Row/Column as a parent and only Text as a child, then fed it a Column on purpose.

![Panel B: UNALLOWED_CHILD, the surface was never created](/images/a2ui-1.0/fig-b.png)

The response is the first of those two lines:

> UNALLOWED_CHILD · Container 'btn' (MyButton) cannot contain child 'box' (Column). Allowed children: ['Text'].

The surface was never created; that region of the screen reads "message rejected". In other words, validation happens before any widget is built, so you never get half a broken interface.

Whether that constraint is worth turning on depends on the scenario. What it blocks is the model's urge to pile every component it has into one place, a `DataTable` inside a button and so on. But **it only protects UI structure**: whether that button can issue a refund, or open someone else's medical record, is beyond the catalog's reach. That is still server-side work.

There is another cost: rejecting the whole message means a full resend. In my experiment I sent exactly one message, so the surface simply does not exist; in a real app you need a path for "the agent retries after rejection", or the user stares at a blank screen.

## One surface, two catalogs

In 0.9 a surface could carry exactly one catalog, so a product team that wanted custom charts had to hand-merge base components and business components first. 1.0 lets you register several at once, with `@catalogId` on a component pointing back to its source.

I registered the basic catalog plus my own `MyButton` and mixed them in one surface. Panel C: a Text from the basic catalog on top, the custom MyButton below, `errors=0`.

![Panel C: two catalogs interleaved in one surface](/images/a2ui-1.0/fig-c.png)

This helps with team boundaries: one set of base components, one set of business cards, one set of charts, each shipping on its own schedule. But remember one thing — a custom component has to be implemented again on every renderer. A catalog does not conjure native Android and iOS controls out of nothing.

## How much Express saves

The model does not have to emit wire JSON. Express is a compact notation — `$/path = value` plus nested constructor calls — that the server compiles back into standard messages. Official numbers, median across 54 samples, `gemini-3.8-flash`, `temperature=0`:

- Input tokens 10,980 → 6,000, down 45.4%
- Code output tokens 807 → 297, down 63.2%
- 53/54 passed first try, identical for both formats

I counted it myself as well. Taking the pair of equivalent examples in the official docs (Card wrapping a Column wrapping two Texts and a Button), Express with indentation and blank lines stripped is 219 characters; the tightest possible wire JSON is 823, a 73.4% gap.

![Express: 219 characters. Wire JSON: 823](/images/a2ui-1.0/fig3.png)

The official blog says 46%; their example has five components, mine has six, so the ratio differs. Same direction, same order of magnitude.

The boundary of that claim needs stating: Express is a **model-side** format. JSON still goes over the wire, and the client changes not one line. It saves tokens and time-to-first-paint, not rendering performance.

## When not to use it

Not every screen is worth generating. Login, settings, navigation, fixed forms — their structure never changes, and re-drawing them through a model every single time is a net loss.

If your project is Android-only, keep generative UI off this quarter's plan. The Jetpack Compose renderer has no stable release; 1.0.0-alpha02 dates from October 21, and Google itself says 1.0 is still on the way. Flutter's package is moving; Compose is waiting on a version.

Businesses that need strict auditability should hold off too. The catalog blocks structure. Business rules, permissions and money math still live in your own code. A generated interface answers "what does it look like", not "is this allowed".

The real fit is where interface structure changes with the question: one-off analysis cards, comparisons across several datasets, approvals and next actions. In Google's restaurant example the user asks "the host for Saturday's dinner is allergic to shellfish, does the menu need to change", and the answer is a card listing only the substitutable dishes, instead of making them filter the menu themselves.

## So let me just say it

Where A2UI stands today: the protocol is stable, the Flutter renderer is usable, and native Android is one stable release short. There is not much prep work on the Kotlin side — a catalog is a description file, so design it ahead of time; the rendering layer waits for Compose to ship.

What bothers me is the version-management layer. Protocol 1.0, package 0.4.0, core 0.8.0, Compose alpha02 — put those four numbers side by side and the reader's first reaction should be "which one am I actually supposed to install". That gap should not have to be absorbed by a parenthetical in somebody's blog post.

Do you have a scenario where "the AI answers, then the user tweaks it and confirms"? If so, would you bring in a Flutter dependency for it, or wait for the Compose stable release? I lean toward the former for validation and the latter for production, but I have not settled that one myself.
