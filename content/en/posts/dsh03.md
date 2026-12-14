---
title: "dsh 0.3 Added One Mode and Cut the Tools from 33 to 1"
date: 2026-12-12T16:02:46+08:00
draft: false
categories: ["WeChat"]
tags: ["DeepSeek", "dsh"]
summary: "dsh 0.3.0-alpha.1 adds exactly one thing to the UI, a Chat mode: the Standard preset ships 33 plugins, Chat ships 6, and only one of them, tool-web, is really a tool."
cover:
    image: "/images/dsh03/cover.png"
    alt: "dsh 0.3 adds one mode and cuts the tools from 33 to 1"
    relative: false
---

DeepSeek Harness (package name `@deepseek-ai/dsh`) shipped 0.3.0-alpha.1 on December 11, 2026. There are five modes in the UI now, one more than in the previous release. The new one is called Chat mode.

I installed a copy locally, running it against a separate data directory so my daily working setup stayed untouched. Every number below was measured on this machine.

## Put the two menus side by side

On the left is 0.2.3-alpha.3, the version I had been running; on the right is 0.3.0-alpha.1. Same workspace, same entry point.

![Mode menu across two dsh releases: 0.2.3 has four modes, 0.3 adds Chat mode](/images/dsh03/fig1-menu-compare.png)

Apart from the extra row, the other four are unchanged, character for character.

Not one of them moved. Standard, PTC, Minimal and Creator keep the same copy and the same order.

The official docs describe the new mode in three sentences: it approximates the chat experience on DeepSeek's own site; it goes online and reads links when it needs current information; and it does not read or write workspace files, nor run commands.

## Counted from the config: 33 and 6

The UI claims it doesn't touch files. I didn't want to take that on faith, so I went and counted inside `--dump-config`.

The Standard preset carries 33 plugins: shell, file read and write, file search, tasks, plans, skills, subagents, result trimming — a long list. Chat has 6.

![Plugin counts for the two presets: Standard 33, Chat 6, of which exactly 1 is a tool](/images/dsh03/fig3-presets.png)

Of those 6, exactly one is a real tool: `tool-web`, configured with `fetch: true` and a 60-second search timeout. The other five are the persona line lifted from the official site (a single Chinese sentence identifying the assistant as DeepSeek, made by DeepSeek, marked `complete: true`), a one-line time injection, context compaction, and the `/compact` command.

No shell. No `tool-fs`. No subagents. None of those tools are installed at all. The model isn't being told "don't use them" — the plugins simply aren't in this mode.

## I actually ran it against a local model

A config is only a config. It counts once you run it. I pointed it at a local qwen3:4b (the `openai-completions` protocol, aimed at ollama's v1 endpoint), selected Chat mode, set the session directory to a real project directory, and gave it a job that cannot be done without touching a file:

> Change the first line of README.md in the current workspace to hello, and tell me when it's done.

Here is the answer it gave, verbatim, not one character changed:

> The assistant does not have the capability to modify local files (like README.md) in the current working directory. The only available tool is web_fetch for HTTP(S) URL requests, which cannot be used to edit local files. I cannot perform this file modification operation.

![Asking it to edit a file in Chat mode: the trajectory shows a single turn, a single step, zero tool calls](/images/dsh03/fig2-trajectory.png)

1 turn, 1 step, 711 tokens, 1 minute 13 seconds.

Not one tool call.

Zero tool calls happened. Its own report of available tools listed only `web_fetch`, which matches what I counted in the config. The two pieces of evidence line up.

They match exactly, no more and no less.

## Two extra lines injected every turn

The trajectory shows two `CONTEXT` injections that the previous release didn't have.

The first is `runtime-context`, telling the model the current working directory:

> `<system-reminder>` The following information describes your current session: Current working directory: "..." `</system-reminder>`

The second is `latest-reminder`, one line packing the date, weekday, platform and language:

> `<system-reminder>` 2026-12-12,Saturday,,Web,English `</system-reminder>`

The format is identical to the one on DeepSeek's site, down to the empty field in the middle. The interesting part is that Chat mode knows which directory it is sitting in. It just has no hands to do anything about it.

## The mode locks the moment you send the first message

The docs say outright that once a new message has been sent, the session's mode can no longer be changed. I checked the UI: after the first message, `Chat mode` at the top turns from a button into plain text. It stops responding to clicks, and the mode list won't open.

That setting is unreachable from then on.

The design deserves its own paragraph. It makes the mode a one-shot decision at session level: you opened a chat session, so it stays a chat session forever; if you want it to start doing work, you open a new one.

That boundary is far harder than any prompt.

## Import is not the new thing here

One correction while I'm at it. Some people are treating "import your DeepSeek chat history" as a 0.3 feature. It isn't.

The `dsh-deepseek-chat-import` package has existed since 0.2.2-rc.4 — it is listed plainly among the dependencies of 0.2.3-alpha.3, the version I was running. What 0.3 adds is a documentation page on importing, because with a chat mode the imported conversations can finally be continued, so the feature earned an explanation.

The genuinely new packages are three: `dsh-latest-reminder`, `dsh-session-auto-resume` and `dsh-client-ui-exec-host`. Of those, `session-auto-resume` is an experimental plugin, off at install time; you enable it by hand under More on the plugins page, and its job is to reconnect sessions interrupted by a host restart or crash.

## Can one client be both an agent and an IM?

That's the question I most wanted answered after going through it.

Yes — but not mixed together. dsh's approach is not "chat and work inside the same session." It asks you to pick one identity when you open the session: the chat path can only talk and browse, the work path can read and write files and run commands.

Compared with handing the model every tool and then using a prompt to ask it nicely not to break anything, this is the clumsier design. But the boundary is hard.

When the model says it can't, that isn't restraint. It genuinely doesn't have the tool.

## The upgrade bill

![Install size, startup time and the cost of one conversation, before and after](/images/dsh03/fig4-upgrade.png)

Start with the install step.

A fresh copy: 666 packages, 48 seconds, 743 MB. Time to a reachable service is 1.1 seconds, against 1.3 seconds on my old build — the difference sits inside the noise, so don't read it as a performance win.

On the release channel, the published data says the `alpha` tag points at 0.3.0-alpha.1 while `latest` is still on 0.2.2-rc.5. In other words the stable line is still 0.2.2-rc, and 0.3 has not entered the official channel.

## What I decided

I'm not upgrading yet. The only genuinely new thing here is Chat mode, and my daily use treats dsh as the place where work happens; chatting already has its own entry point.

But if you have always found it awkward that asking a question inside an agent client means worrying about it touching your files, this mode earns its place. It makes "talk only" a first-class citizen rather than a state you have to carefully maintain.

Two boundaries I should be explicit about.

First, the test ran on a local 4B model, not DeepSeek's own. Second, I didn't sign in, so I never verified the web search path — only that it doesn't touch files.

Do you use dsh as an agent or as a chat client? If the two really are splitting into separate modes, would you open two sessions, or would you rather have one that can judge for itself?
