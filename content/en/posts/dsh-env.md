---
title: "dsh can run its tools on a remote box. So what?"
date: 2026-12-06T15:30:02+08:00
draft: false
categories: ["WeChat"]
tags: ["AI Agent", "DeepSeek Harness", "SSH"]
summary: "Five probes against a real SSH target: read passes, write only inside the directory you picked, remote bash refuses outright on macOS, and skip cwd and the fence grows to your whole home."
cover:
    image: "/images/dsh-env/cover.png"
    alt: "dsh can run its tools on a remote box. So what?"
    relative: false
---

On December 5, 2026, DeepSeek Harness shipped 0.2.3-alpha.4 with an experimental plugin called **Environment**. In one line: it lets `read`, `write`, `edit` and `bash` execute on another machine over SSH, governed by a sandbox policy.

The release notes describe the feature in a single sentence and ship no configuration example. The only thing you can actually copy is an overlay in the plugin README, and that snippet is written for the PTC root.

I installed it, pointed it at this machine's own sshd, and ran it. Three gotchas, plus a clear picture of what the plugin can and cannot do.

## Setup: don't touch the profile you use daily

This is an experimental plugin. Wreck the profile you use daily and you start over. So I built a second, separate install:

- alpha.4 into its own prefix, `~/.dsh-alpha4`
- `DSH_HOME=~/.dsh-lab` for a fresh, isolated profile
- the plugin layered on at launch with `--patch`, leaving the profile file untouched

Three lines of overlay do it. The fourth field, `node`, is what I added after the first gotcha bit me.

![The overlay and the raw reply from switching hosts](/images/dsh-env/fig1.png)

After the switch, the runtime context the model sees becomes "Tool calls now run on 'lab'". Tool names stay the same, arguments stay the same — only the side doing the executing changes.

That design is right, in my view. No second set of `remote_read` tools, and no second calling convention for the model to learn.

The cost is implicit: the same `read` sometimes reads locally and sometimes on another box, and only the returned path tells you which.

## Gotcha one: the node your SSH lands on is not the one you think

The first host switch failed outright:

```
Error: Node 26.12.1 on localhost is unsupported;
expected ^24.22.3 || >=26.13.1.
code: ENVIRONMENT_SSH_NODE_UNSUPPORTED
```

![Same node, two versions](/images/dsh-env/fig3.png)

Same account, same machine: the interactive shell has node 26.13.1, while a non-interactive SSH session gets 26.12.1. The former picks up `/opt/homebrew/bin` through `.zshenv`; the latter only has `/Users/hermes/.local/bin:/usr/bin:/bin`.

The remote daemon runs on that machine's node, so if the version is too old it never starts. A source comment points at the check: the `src/bootstrap.ts` in `dsh-environment-ssh` fails `satisfies(response.nodeVersion, bundle.node)` and throws `ENVIRONMENT_SSH_NODE_UNSUPPORTED`.

The fix is to hardcode the path in the `environment-ssh` config: `node: /opt/homebrew/bin/node`.

The `node` field defaults to `'node'`, which means "find it on the remote PATH". That default bites often. nvm, Homebrew and the system package manager each install a copy, and the non-interactive shell's PATH is usually the weakest of the three.

## Gotcha two: bash refuses to run on a macOS target

After the switch, `read` worked and `write` worked. Then `bash` reported:

```
Error: sandbox mode "workspace-write" is requested on a darwin daemon,
which has no usable sandbox runner; refusing to run the command unconfined.
Install bubblewrap on that host, or switch the caller to danger-full-access.
```

It would rather refuse than run unconfined. The reason is concrete: `workspace-write` confines commands with bubblewrap, and bwrap is a Linux tool that macOS does not have.

The plugin README says so under "Known limits": a bash command under `read-only` or `workspace-write` needs a usable sandbox runner on that host, and otherwise fails with `SANDBOX_UNAVAILABLE` "rather than running unconfined".

The same `hostname` locally returns `mac-mini.local` with no complaint. So this is not a problem with the command; the target machine lacks a component.

Switching to `danger-full-access` made remote `bash` work. The price is no fence at all.

## Gotcha three: skip cwd and the fence root becomes your whole home

This is the one to watch.

The first time I switched hosts I passed no `cwd`, and the reply said `/Users/hermes`. Then I asked it to write a file into `/Users/hermes/.local/bin/`, and **it worked**.

Because the file fence is not rooted at your local project directory. It is rooted at whatever directory you pass to `change_host`. Omit it and the fence falls back to the daemon's working directory — your home. The whole home counts as "inside", so every write passes.

Pass an explicit `cwd` and the fence tightens immediately:

![Five probes, one pass each](/images/dsh-env/fig2.png)

In the same session, a write inside the selected directory succeeded and a write outside it was blocked with `FS_SANDBOX_DENIED`.

So the security boundary of this plugin does not live in the plugin. It lives in the `cwd` you pass.

Pass home and you have no fence. Pass the project directory and you have one. Nothing in the response distinguishes the two — both report success.

## What it actually does

After the runs, the table looks like this:

- **Read**: not fenced. Whichever machine you pick, you can read any path on it.
- **Write**: writable only inside the selected directory. Outside it fails with `FS_SANDBOX_DENIED`.
- **bash**: works under `workspace-write` on a Linux target that has bwrap; on a macOS target, either give up the fence or skip this mode.
- **Subagents start locally**: regardless of the parent session's host, children begin on the local machine.
- **A session that entered a worktree cannot switch hosts**: local directory semantics don't mix with remote, and the switch is blocked with `HOST_SWITCH_AFTER_WORKTREE`.
- **No approval prompt**: remote calls don't ask; the policy is the only gate.

That last one deserves its own paragraph.

When I ran `bash` locally to write a file, I hit a system-level `Operation not permitted` — an outer sandbox was watching. Remote calls have no such layer; only DSH's own policy stands in the way.

So the same `write` is checked twice locally (system plus DSH) and once remotely (DSH only). Fewer layers, not more.

## Is it really going over SSH?

I was suspicious too: same paths, same filesystem — maybe it was pretending.

I sampled `lsof` from another terminal while it ran, and one session showed two ESTABLISHED connections:

![lsof sampling and connection cost](/images/dsh-env/fig4.png)

One is the `ssh` client, one is `sshd-sess`, and the pair lines up. It really executes on the other side.

I measured the cost as well. A bare SSH handshake took 0.09, 0.10 and 0.11 seconds across three runs; adding a remote node probe made it 0.19 seconds.

Spread over the dozens of tool calls in a session, that's negligible. Just don't put it in a tight loop — every environment open starts a fresh stdio execution process, which is the plugin README's own wording.

There is also an invisible cost in tokens. The README states roughly 150 tokens of fixed schema per request in `switch` mode, about 8 more per registered environment, and around 60 tokens of runtime context when a remote host is selected versus 12 locally.

## A different question: what does it let you do?

The gotchas answer "does it work". The interesting question is what it makes possible that wasn't before — in other words, which piece of work it removes.

![The thing it replaces](/images/dsh-env/fig5.png)

The answer in one line: it trades "bring the environment to the agent" for "send the agent to the environment".

![Three layers of payoff](/images/dsh-env/fig6.png)

Layer by layer:

### One: the same tools, executed elsewhere

This is what the plugin name promises, and the most direct layer.

Before, making an agent work on a build machine left three options: install the repo, the SDK and all dependencies over there; run two clients with two setups; or don't cross machines at all.

Now you install no client, configure nothing on two sides, and just move the execution surface. Tool calls land over there, and nothing on this machine — directories, PATH, toolchain — has to be prepared.

The most valuable shape of this is the build machine: compiling, running tests and building images already need a main machine, and once the agent switches over, that machine needs no second client.

### Two: this machine doesn't need that toolchain

This is the layer users feel immediately.

To inspect nginx logs, nothing beyond `ssh` needs to be installed here. To run a binary that only builds on Linux, no cross-compiler is needed. To touch hundreds of small files on a NAS, no SMB mount and no file-by-file dance.

Tools run on the target; this machine only issues instructions and reads results. In that direction, the laptop degrades into a screen.

### Three: one directory, not two

This is the layer I care about most, and the one the official copy doesn't spell out but the implementation already does.

The traditional approach keeps two copies: edit locally, transfer to the remote, run there, transfer results back, and drift apart the moment you look away.

Host selection lets you point at a target directory, and from then on you work against the **same directory**. What `read` reads, what `write` changes and the working directory `bash` runs in are all one thing. What you save isn't operations; it's an entire class of "which copy did I just change" mistakes.

In cross-machine work this layer is worth more than the first two, because the cost of crossing machines was never the few seconds of transfer. It is the instant the two copies stop agreeing.

## Three things I saw in the raw output

Not a feature list — the actual results from three scenarios.

**One: after the switch, the same command lands on the other side.**

```
<input>  {"host":"lab","cwd":"/Users/hermes/wechat/labs/dsh-env"}
<result> Tool calls now run on "lab" (Lab box) in "...dsh-env"
```

Every `read` and `write` follows. The model never sees the word "remote"; it just works in a different directory.

**Two: the fence really blocks.**

```
<input>  {"file_path":"/Users/hermes/wechat/labs/dsh-env/inside.txt"}
<result> Created file

<input>  {"file_path":"/Users/hermes/outside.txt"}
<result> Error: [sandbox: file access denied under workspace-write mode]
         code: FS_SANDBOX_DENIED
```

Same session, inside the directory works, outside it is refused immediately.

That only holds if `cwd` is right. The gotcha-three case — omitting it so the fence falls back to home — is fatal here: you believe the agent can only write inside the project, while in fact it can write anywhere under your home, silently.

**Three: connection cost is acceptable.**

`ssh localhost true` took 0.09, 0.10 and 0.11 seconds. A real cross-machine hop adds network latency, maybe 5 to 20 milliseconds for a box in the same city.

So this isn't a thing that makes each call faster. It's a thing that means you don't have to install anything on some machine. The time it saves is in preparation, not execution.

## What it replaces is "moving the environment"

The old approach brought the environment to the agent's feet: install dependencies, build images, reproduce the project.

This plugin inverts it: send the agent to the environment.

The biggest winners are the machines where setting up the environment costs more than the work itself — build boxes loaded with specialized toolchains, intranet hosts only they can reach, thin clients with far more permissions than a laptop.

For an individual developer, the concrete gain is simpler: no more stocking a runtime per project on the laptop.

## Limits

The "remote" I used is this machine's own sshd: the same box, a different login channel. That's enough to show the channel is real and the fence really blocks, but it cannot show cross-machine network isolation, cross-machine latency, or the bwrap path on Linux.

I ran everything with `--approval-policy never`, because headless mode has no approval UI. The web client with an interface may behave differently; I did not test it.

The plugin is officially experimental, Windows is explicitly uncovered, and the interface can change at any time. If you want to try it, isolate it the way I did and keep it off the profile you rely on.

This was measured against alpha.4, released December 5, 2026. If the next version renames a config field, the overlay here needs rewriting.
