---
title: "Three New dsh Plugins: Two Want an Account, One Isn't in the Web Client"
date: 2026-11-29T09:07:44+08:00
draft: false
categories: ["WeChat"]
tags: ["DeepSeek", "dsh", "插件"]
summary: "dsh 0.2.3-alpha.3 adds voice input, read aloud, and Office preview; only voice input works right away on this machine, at the cost of 1 GB of disk and ten minutes of setup — and the npmmirror copy is still a 404."
cover:
    image: "/images/dsh-a3/cover.png"
    alt: "Three new dsh plugins: two want an account, one isn't in the web client"
    relative: false
---

dsh 0.2.3-alpha.3 adds three plugins: voice input, read aloud, and Office preview. I upgraded on this machine, installed them, and clicked through the plugin page. Of the three, only voice input works immediately here, and even that costs 1 GB of disk and ten minutes of setup:

- **npmmirror can't install this version.** `@deepseek-ai/dsh-tool-document` returns a 404 on the mirror; you have to switch to the official registry.
- **Two plugins need a DeepSeek account.** Without one, the read-aloud button never appears, and voice input can only fall back to a local model.
- **Installing Office preview changes nothing.** The bundle is enabled in the profile, both config lines are present, and the web client's plugin list can't find it.

The release notes list four new plugins; the fourth is IM messaging. But the 0.2.3-alpha.3 npm package only installs three optional bundles. I never found the IM one.

## Installation first: the mirror blocked it

Per the GitHub releases page, 0.2.3-alpha.3 went out on November 28, 2026 at 12:36 UTC, and the announcement says four plugins were added. I ran `npm i -g @deepseek-ai/dsh@0.2.3-alpha.3` on this machine and it failed on the first attempt with:

> 404 https://registry.npmmirror.com/@deepseek-ai/dsh-tool-document/-/dsh-tool-document-0.2.3-alpha.3.tgz

Adding `--registry=https://registry.npmjs.org` got it installed, and this machine went from `0.2.2-rc.5` to `0.2.3-alpha.3`.

Worth noting while we're here: the alpha.2 release notes had exactly one item — raising the Node requirement to 24.22.3 or 26.13.1 — and the team cut a release just for that. This box runs 26.13.1, right on the line.

![Six numbers from the upgrade on this machine](/images/dsh-a3/fig4.png)

The three plugins aren't enabled by default. They live in `OPTIONAL_BUNDLES`, and you add them to the profile yourself:

```
dsh plugin --profile web add @deepseek-ai/dsh-read-aloud-bundle@0.2.3-alpha.3
  @deepseek-ai/dsh-experimental-voice-input-bundle@0.2.3-alpha.3
  @deepseek-ai/dsh-office-frame-forwarding-bundle@0.2.3-alpha.3
```

pnpm works out of the profile's own directory and pulled 24 packages in 2.4 seconds, then wrote them into `dsh.profile.bundles` automatically. No traps in that step. The traps come later.

## What the plugin page actually shows

Restart the web profile and the experimental section has six entries:

![Experimental plugin list, with voice input and read aloud already on](/images/dsh-a3/fig1-plugins.png)

Those six are voice input, read aloud, custom plugin indexes, automatic authorization review, change requests and worktrees, and connectors. The first two are switched on because I added their bundles to the profile. The other four ship with the package and default to off.

Office preview isn't in that list. Its configuration did load, though:

`--dump-config` shows two lines left: one with id `frame-forwarding`, pointing at `@deepseek-ai/dsh-frame-forwarding`; another with id `office-preview`, pointing at `@deepseek-ai/dsh-client-ui-office-frame-forwarding`.

Both lines present in `--dump-config` means the host side came up. The package README says the plugin's native frames are owned by Desktop and **rendered only in Desktop**; on the web it falls back to the existing PDF and spreadsheet preview.

Desktop on this machine is still 0.2.1-rc.2, so I never exercised the native preview. All I can claim is "installed, enabled, absent from the web client." Not "broken."

## Voice input: cloud wants an account, local wants 1 GB

The detail page lays out both paths clearly.

![Voice input: cloud needs a login, the local model starts at 1 GB](/images/dsh-a3/fig2-voice.png)

The recognizer defaults to `auto`, and the order `--dump-config` prints is:

`defaultProvider` is `auto`, and `autoOrder` is `deepseek-asr` followed by `sensevoice-local`.

Signed into a DeepSeek account or with an API key configured, you go through cloud recognition and download nothing. Otherwise it falls back to SenseVoiceSmall, INT8 quantized. The official numbers are roughly 1 GB of disk, roughly 1 GB of memory, and 10 minutes of first-time setup depending on your network.

One line on that page is easy to miss: audio is recognized on the machine running DSH, and if the model needs downloading, that machine has to reach whichever download source you picked — configure a proxy if necessary. In my case it only worked with a proxy hung on the shell.

The boundary here is that "local" doesn't mean "free": 1 GB of disk and 1 GB of memory buys you dictation with no network. The cloud path costs privacy — your recordings go to DeepSeek's service.

## Read aloud: no sign-in, no button

The first line on the read-aloud plugin page is this:

> Sign in to DeepSeek or configure an API key to show the Read aloud button under replies

So without credentials you don't see the speaker icon, and you can't test it. That's a harder wall than voice input has; voice input at least offers a local fallback.

![Read aloud: Stella voice, billed per character, ten languages](/images/dsh-a3/fig3-readaloud.png)

Once you have credentials, only three things are adjustable: voice (Stella, female; Tide, male), segment length, and the low watermark.

I read the segment defaults out of the `dsh-read-aloud` source, where they sit on a zod schema: `segmentSeconds` defaults to 30 seconds (range 5–300), and `dispatchBelowSeconds` defaults to 15 seconds. In other words, segments are 30 seconds long and it requests the next one when 15 seconds are left.

Billing is by submitted characters, with CJK counted as 2 units, capped at 10,000 units per request — which works out to at most 5,000 CJK characters at a time. The design note from November 23 says playback submits segment by segment as it progresses, and stopping early only bills the segments already requested, at most one extra segment plus 15 seconds.

Ten languages are listed: Mandarin, Cantonese, English, Japanese, Korean, Malay, Arabic, Indonesian, Thai, and Vietnamese. The language is detected from the text; the UI doesn't let you pick.

## The Office plugin: three capabilities in three places

This needs untangling, or you'll assume it's all one thing. Per the design note from October 31, the Office side has three capabilities, and the team says they belong to three different deployment layers.

Native preview lives only in Desktop. On the web you get the PDF and spreadsheet fallback rendering, which I covered above.

The third is three tools for the agent: `document_render`, `document_convert`, and `document_recalculate`. Both the standard and PTC presets mount them, which means the web client can use this set too.

The conversion matrix is hardcoded: Word produces `pdf`, `docx`, `odt`, `txt`; Excel produces `pdf`, `xlsx`, `ods`, `csv`; PowerPoint produces `pdf`, `pptx`, `odp`. Converting to CSV with a multi-sheet workbook requires specifying `sheet`, otherwise the call errors out.

These three tools aren't resident on every request. They're mounted only after the `office` skill loads, and the official figure is about 1,988 characters of tool declarations in total — a session that never loads the skill pays nothing.

The costs are stated plainly too: converted files land under `$DSH_HOME/office-kit/outputs`, grouped by calling session, and get deleted after the retention period. Hence the advice to copy the path out with a shell command immediately. Remote workspaces (SSH, for instance) can't convert at all, because the remote shell can't read the host's output directory.

## When not to upgrade

If you only run headless or the SDK, this release means nothing to you. All three plugins are client features; voice and Office both hang off the UI.

On Linux, wait. The voice input design note states outright that Windows, real Linux machines, and signed installers haven't been validated, and that local inference was verified only on Node 24 and Electron 44. This machine is macOS, so my results only speak for macOS.

If you want Office native preview, you need a newer Desktop build first. The web side only has the PDF and spreadsheet fallback, and that isn't going to change.

What's actually worth doing today is a different case: you type long prompts into dsh every day, write up meeting notes, have it read documents. Voice input and read aloud are built for exactly that.

## So let's be blunt

Of the three, voice input is the only one that's "install it and it works, no account required," and the price is that 1 GB. Read aloud is cleanly built, but it hands the decision of whether you can use it to your account status. Office preview is a third case entirely: the capability lives in Desktop, the web client doesn't even show an entry point, and users will conclude the plugin didn't install.

What bothers me is that the release notes and the actual package don't match. Four plugins in the notes, three bundles in the package, and the IM one is in neither `OPTIONAL_BUNDLES` nor the dependencies. That's not a bug, but it sends anyone following the notes on a wild goose chase.

Which version of dsh are you on? If you've enabled voice input, how long did the first setup take and how much disk did the model eat? I haven't clicked that download button yet — 1 GB is easy to bring in and a nuisance to clean out.
