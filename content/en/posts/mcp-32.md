---
title: "MCP patched 32 holes, and 5 of them let your box run someone else's command"
date: 2026-12-07T08:10:59+08:00
draft: false
categories: ["WeChat"]
tags: ["MCP", "Security", "AI Agent"]
summary: "MCP v2.7.0 shipped 32 security advisories in one release. All five criticals sit in mcp-server-git, all with the same root cause, and none of the 32 carries a CVE, so your scanner says nothing."
cover:
    image: "/images/mcp-32/cover.png"
    alt: "MCP patched 32 holes, and 5 of them let your box run someone else's command"
    relative: false
---

Let me start with the numbers, because they argue better than I do.

At 09:05 UTC on December 5, 2026, the official `modelcontextprotocol/servers` repository shipped v2.7.0. It carries no features, only fixes: **32 security advisories — 5 critical, 11 high, 9 medium, 7 low**.

One line in the release notes deserves quoting on its own: "earlier versions remain affected." If you don't upgrade, the holes stay exactly where they are.

This isn't one server being written badly. It's an entire pattern — treating repository content as an execution source — failing at once under agent workloads.

## What 32 fixes touched

The affected packages are the official reference implementations: the ones most teams copy, or depend on directly in production. Seven packages this time:

![MCP v2.7.0 fixes 32 advisories: 5 critical, 11 high, 9 medium, 7 low, across seven packages](/images/mcp-32/fig1.png)

They are `mcp-server-git`, `mcp-server-fetch`, `mcp-server-time`, `server-filesystem`, `server-memory`, `server-everything` and `server-sequential-thinking`. The last two are the easiest to overlook, and they shipped in the same batch.

One detail worth noting: **none of the 32 advisories carries a CVE.** I opened the advisory pages one by one from the IDs in the release notes; each says "No known CVE" and the CVE field is empty. Technical details and reproduction steps went to maintainers only, so there is nothing to find in NVD, and `pip-audit` and Dependabot most likely stayed silent.

If you were counting on scanners to catch this, you came up empty.

## Five criticals, one disease

I pulled the summaries from the release notes, and all five point at the same design flaw: **Git lets a repository's own configuration decide which program gets executed.** And `mcp-server-git` exists precisely so an agent can operate on a repository that may have come from someone else.

- `GHSA-3r4g-w7c3-fqrx` (CWE-78): `git_merge` and `git_branch` execute whatever `gpg.program` the repository's `.git/config` specifies. The repo names a signing program; the server runs it.
- `GHSA-72h3-v69g-xwxj`: `git_add` executes a submodule's filter command when the gitlink mode isn't `160000`.
- `GHSA-crwj-9h86-9238`: an index that can't be expanded lets a submodule filter driver run.
- `GHSA-pjvq-3c9r-6h2q` (CWE-436): the `harden_repo` hardening path ignores `core.worktree`, so a repo's custom filter still executes. The most telling of the five: the protection exists, and its authors never considered that an attacker can move where the repository root is.
- `GHSA-xg98-h8vw-5545`: with the `--repository` flag, the check looks at the bare repo while the actual run happens in a hidden `.git` filter.

![All five criticals live in mcp-server-git: different triggers, one root cause](/images/mcp-32/fig2.png)

In one sentence: **you clone a malicious repository, the agent merely looks at it, and your machine executes the other side's command.**

That is MCP's central paradox. Filesystem, git and fetch servers exist so a model can touch untrusted input, yet the trusted execution environment shares a process, a user and a disk with that input.

## The fence itself is not solid

Most of the remaining 27 are sandbox escapes, which tells you the "fence off a directory with `--repository` and `--read-only-dir`" approach has holes of its own.

- `GHSA-c3ph-h254-3cg4`: a symlink exemption in the hooks directory lets `git_merge` write outside `--repository`.
- `GHSA-v8h9-x96f-6g9w`: `git_checkout` writes outside the repository through a `.git` symlink planted in the worktree.
- `GHSA-m7x8-g56j-mf4q`: a hardlinked reflog escapes the repository boundary.
- `GHSA-74fx-4rhc-wgcp`: `--read-only-dir` is bypassed on case-insensitive mounts.
- `GHSA-wvx6-97c6-mr3g`: `move_file` combined with an intermediate symlink bypasses a read-only directory.
- `GHSA-q89q-hqvh-9586`: `core.attributesFile` makes a repository leak partial content of files outside `--repository`.

![Symlink and read-only bypasses among the other 27](/images/mcp-32/fig3.png)

Two more show attackers using Git's own version features.

`GHSA-j4hr-p3xr-v32q`: config-based hooks, new in Git 2.54+, let a program execute during `git_status`, sidestepping the existing hook hardening.

`GHSA-vv37-2wgg-9rq6`: a filter defined in an include file that a git command creates itself gets executed by that command's child processes — poisoning itself.

Over in fetch and filesystem the issues are old-school denial of service and information leaks: a small page OOMs the server during Markdown conversion, a robots.txt with a User-agent group triggers quadratic memory growth. Even some of the lows are ugly — a punycode character set can stall a server for 16 minutes.

## I checked my own machine

After reading the advisories, the first thing I did was check my own exposure. The machine is a Mac mini running two agent clients daily.

I checked four places: `pip list` has no `mcp-server-*`, `npm ls -g` has only `mcporter@0.7.3` and `mcporter list` returns "No MCP servers configured", `uv tool list` is empty, and the dsh config file has no MCP entries.

The answer was zero. I have no affected server installed.

![Four checks on this machine: pip, npm, mcporter, uv, dsh — nothing affected](/images/mcp-32/fig4.png)

That result isn't something to feel good about. It means I'm safe by luck, not by any line of defense. I ran no assessment at all; I simply hadn't installed one yet. If you do run the filesystem or git server, the first thing to check is the version, not the logs.

## mcpfs pushes the attack surface further out

On December 1, OpenAI open-sourced `mcpfs`, a Rust program that mounts an MCP server as a read-only Linux filesystem. It turns tools under `tools/` into executable scripts and `resources/` into files, mounting over FUSE locally or into a VM over vhost-user virtio-fs.

The README says plainly that it is a **developer demo and is not production ready**, and adds: only use it against servers you trust.

Put that next to the batch of holes above and the conclusion is uncomfortable:

1. Calling MCP used to be one JSON-RPC message. Now you can run the other side's tools as commands, and `ls tools/` shows the entire attack surface.
2. If the mount point is a malicious server, the scripts under `tools/` are the other side's, and the boundary shifts from "will the model call this" to "will you type this command".
3. A read-only mount protects files. It does not protect execution.

It isn't necessarily wrong. But making "tools are commands" explicit moves the trust question for MCP servers from model safety to supply chain. Installing a third-party server and `curl | bash`-ing a script now carry very similar risk models.

## What you can do today

In the next fifteen minutes:

1. Upgrade those seven packages to the versions in the table; `mcp-server-git` must be ≥ 2026.12.5.
2. Check the server commands in `mcp.json`, `claude_desktop_config.json` and your IDE plugin. Many teams pull the latest via `npx` in client config and dodged this by accident; others pinned an old version and walked straight into it.
3. Don't count on CVE scanning. These advisories have no CVE IDs, so version comparison is the only way.

Architecturally, this week:

4. Give each server its own container, sharing neither user nor home with the host. Mount only the directories a filesystem server truly needs, and mount them `:ro`.
5. Read-only all the way. `--read-only-dir` alone is not enough — the bypasses above prove it. Stack a container, a read-only mount and a separate user.
6. Disable tools you don't use. If the business doesn't need `git_add`, `git_merge` or `git_checkout` from the git server, don't expose them to the model. Shorter tool lists mean smaller attack surfaces.
7. Keep the agent away from untrusted repositories. When you must handle an outside PR or a third-party repo, do it in a throwaway container or VM and destroy it afterwards.

## Should you act on this release?

Yes, and at higher priority than most things that look more serious.

MCP is two years old, with 700 million monthly SDK downloads and more than ten thousand connectors. The ecosystem is moving faster than the security model, a phase every protocol goes through. But agents differ from ordinary libraries: **poison a library and your build breaks; poison an agent and what breaks is the key you handed it.**

Not one of these 32 requires a clever exploit. They are configuration-as-code, symlinks and path traversal — tricks that are twenty years old. What's new is that there is now a tireless executor that tries paths on the attacker's behalf, running the old playbook to completion.

So, a question to leave you with: how many MCP servers are you running, and at what versions? Mine was zero, which is why nothing happened to me. If yours isn't zero, go look up the version numbers — that's worth more than finishing this post.
