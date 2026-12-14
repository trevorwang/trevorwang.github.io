---
title: "Still Switching to a Browser to Review PRs?"
date: 2026-12-13T09:10:56+08:00
draft: false
categories: ["WeChat"]
tags: ["DeepSeek", "dsh", "Code Review"]
summary: "0.3.0-rc.1 moves code review into the client: three lists, a 17-file split diff, a Chat tab bound to the PR. The page renders in about 1 second, a local 4B model didn't finish one turn in 5 minutes — and the page is off by default."
cover:
    image: "/images/dsh-review/cover.png"
    alt: "Do you still switch to a browser to review PRs?"
    relative: false
---

On December 12, 2026, DeepSeek Harness shipped 0.3.0-rc.1, the first release candidate of the 0.3 line. The release notes say it consolidates everything since 0.2.2-rc.5, and one of the items is a new code review page: the PRs relevant to you gathered on one page, with a chat you can open right there so the agent looks at them with you.

I installed rc.1 into a separate directory and walked the whole path, from flipping the switch to completing a review of a real PR. This post is about what that page actually looks like, and where it still expects you to figure things out yourself.

## It's off by default

![Reviewing a PR: where the actions went](/images/dsh-review/fig1.png)

After installing, there is no "Code review" in the left navigation. You have to go to the plugin page, find Change requests & worktrees in the Experimental plugins group, and turn it on. Only then does the entry appear.

![The experimental plugin switches on the plugin page](/images/dsh-review/shot-plugins.png)

The screenshot shows the state after enabling it. The same screen shows the other experimental switches: Computer use off, Voice input and Read aloud on, Custom plugin indexes off. Each one is a separate decision. There is no "enable everything" button.

What the bundle brings isn't just a page — it also adds the worktree tools for the model (`enter_worktree` / `exit_worktree`). Flip the switch and the model's tool list changes too. So this isn't as light as "install a UI plugin."

The prerequisite is that `gh` is already authenticated on the host machine. GitHub status is read entirely through it, and without a login the panel hands you the command directly: `gh auth login --hostname <host>`.

## The page is three lists and a search box

![Three lists and a real PR detail view](/images/dsh-review/shot-list.png)

The left column splits into Waiting for my review, Created by me, and Related to me, each with a count. The middle holds the list, the right shows the detail.

All three of my lists read 0, which looks broken at first glance. In fact the page only lists open change requests by default, and the two PRs my `gh` permissions can see — kmp-shop #6 and #7 — are both merged or closed. Paste a PR link into the search box and hit enter, and it opens directly. That's an entry point the design explicitly documents.

There's also an error sitting at the bottom of the page: `Couldn't read the list on gitlab.com: glab could not start: spawn glab EACCES`. This machine has no glab installed, so the GitLab side can't be read. GitHub is fine. The placement of that error is itself informative: the page reads both platforms uniformly, and when one platform's CLI is missing it hangs a separate error under that platform, complete with a "go to settings" link.

## Opening a real PR: #7, 17 files

![Summary tab: status bar and activity](/images/dsh-review/shot-summary.png)

The top row is status, repository and number, title. The row beneath is author, created and updated timestamps, and branch direction (`feat/keep-signin → dev`).

Three tabs: Summary, Changes +159 −82, Chat.

Summary holds the description and the activity feed, with a status bar on the right reading Closed · 6 months. This PR has no description, and only two activity events: commit `e530697` and its close. Below sits the comment box, labeled Posts to GitHub · Markdown supported — comments posted here really do go to GitHub.

The Changes tab is the part that feels most finished. File tree on the left collapsed by directory, split diff on the right, filters for Interface / Implementation / Tests at the top, a Viewed checkbox and +N −N per file, and in the top right an All commits dropdown, Submit review, and an icon to jump back to GitHub. All 17 files are Kotlin and configuration; one screen is enough to conclude "this PR changed auth storage" — no clicking through files in a browser.

![Changes tab: 17 files, +159 −82](/images/dsh-review/shot-diff.png)

The top row is dense: four filters — All / Interface / Implementation / Tests — an All 17 files dropdown, a `0 / 17 viewed` progress indicator, the +159 −82 total, and a Hide test files toggle. The file tree carries per-file additions and deletions, and the split diff marks changed lines in red and green. Top to bottom it runs from `settings.local.json` through that whole chain of auth-related files to `TokenStorage`.

## From the PR straight into a session: the injected line

![The session, the change request card in the right rail, and usage](/images/dsh-review/shot-chat2.png)

The Chat tab isn't a plain input box. It's "Review kmp-shop #7" — a session already bound to this PR. The input carries the `#7` reference, and three suggestions sit above it: review this change request, check out and run the relevant tests, explain the failed checks.

Send the first message and a line of injected context appears in the session:

```
Change request #7: feat: keeep signin state
https://github.com/trevorwang/kmp-shop/pull/7
```

At the same time a new session shows up in the left sidebar, titled "Change request #7: feat…", with a PR badge. Click Open in main view to return to the main interface and the right rail gains a "Change requests" card reading #7, Closed, +159 −82.

Which is to say: the PR object is the same thing in three places — a list item on the review page, a binding on the session, a resource card in the right rail. That's the actual structure of this change. It isn't just a new page.

## The page is fast; the model is the slow part

![Measured numbers from this machine](/images/dsh-review/fig2.png)

On this M4 / 16 GB machine, the page side is quick throughout: about 1 second from pasting a link to a fully rendered detail view; the 17-file diff flashed a skeleton and nothing more; the Changes tab doesn't stutter.

The slow part is inside a turn. I used `qwen3:4b` on local ollama as the model:

- Ask it for a one-line "acknowledged": 8 seconds, 2.2K token.
- Ask it to read the file list and tell me which Kotlin files changed: still running at 5 minutes, `1 turns 1 steps`, 3.1K token, 32 tok/s, and I stopped it by hand.

That 32 tok/s lines up with what I measured running the same model on ollama standalone earlier (35.8 there). So the slowness isn't the page's fault — it's the model running out of steam on a task that requires reading context and probably calling tools. On the model the team recommends this presumably looks nothing like that, but I can't verify it on their behalf: I don't have a DeepSeek account I can log into.

## The config knobs reveal the design tradeoffs

![Three knobs and one deep link](/images/dsh-review/fig3.png)

Per the documentation, a few parameters are exposed to users: `reviewListIntervalMs` controls how often the list is re-read for a given host, `reviewPageSize` controls how many entries per host per state are read, and `reviewMaxBackoffMs` caps the retry backoff after a failed read. The resource tab in the right rail also accepts `dsh-resource://forge-review/<URL>` addresses, so you can open a change request without going through the list.

I counted the configuration layers while I was at it: under the web profile, standard has 31 plugins, chat 6, ptc 31, minimal 10, cordis 41. cordis carries 10 more than standard, which works out to 32% more — what you can see on the page depends on which preset you run and which packages you installed.

## Limits

I didn't test the GitLab half. There's no glab on this machine, so all I have is the error it printed. I also didn't construct a multi-reviewer scenario — the Waiting for my review column stayed at 0 the whole time, and I don't have a second account to send a review request from.

For states like failing checks and merge conflicts, both PRs I had were already finished, and the status label read "Closed," so I never saw what a red X for a failed check looks like.

One prerequisite that can't be skipped: this whole page requires `gh` to be authenticated on the host. For multiple accounts or enterprise hosts, you configure them yourself under hosts on the plugin page.

As for whether it's worth it: if you review your own PRs every day, or you want to ask the agent on a PR "why was this changed this way," collapsing those four browser switches into one click is real. If you only look occasionally, the install cost — a bundle that needs a restart, plus a working `gh` login — may well be higher than reopening the browser.
