---
title: "omlx Has 25,000 Stars. How Much Faster Than ollama Is It, Really?"
date: 2026-12-09T13:24:25+08:00
draft: false
categories: ["WeChat"]
tags: ["Local Inference", "Apple Silicon"]
summary: "Same M4 / 16 GB, same Qwen3-4B: omlx does 39.3 tok/s, ollama 35.8, llama-server 35.2 — 9.8% faster, almost exactly a tenth; SSD tiering and multi-Mac distribution can't be verified on this machine."
cover:
    image: "/images/omlx/cover.png"
    alt: "omlx Has 25,000 Stars. How Much Faster Than ollama Is It, Really?"
    relative: false
---

omlx is an inference server written for Apple Silicon: continuous batching, a KV cache split into hot and cold tiers, SSD as a second cache level, a menu bar app to manage it, and 25,000 stars on GitHub.

Its entire pitch is that one line — it understands the Mac better than a generic engine does. So I put it on the same M4 / 16 GB, loaded the same Qwen3-4B, and ran it head to head against ollama and llama-server.

## What I'm actually comparing

![Three engines, one machine](/images/omlx/fig1.png)

One model, two weight formats, and there's no way around it: ollama and llama-server both eat GGUF, omlx only eats MLX. So strictly speaking this is not "the same weights" but "the same model in two native formats." Park that here, because every number below has to be read with it in mind.

The ruler is the same one throughout: `max_tokens=256`, `temperature=0`, the same Chinese prompt, a warm-up pass, then median of 5 runs per engine. Testing date was December 9, 2026, and the version of each engine is in the first line of the figure above.

## One request at a time: a tenth of a difference

![Single stream vs concurrency](/images/omlx/fig2.png)

omlx 39.3 tok/s, ollama 35.8, llama-server 35.2.

In percentage terms that's 9.8% faster — almost exactly a tenth. At this magnitude it isn't surprising: MLX is Apple's own array framework and its operators sit closer to the GPU, while llama.cpp and ollama share one general-purpose GGUF kernel set. The real difference isn't here. It's below.

## Concurrency is the watershed, but half of it is a misunderstanding

Four requests at once: omlx does 121.7 tok/s total, 3.1x its single-stream number; llama-server 95.1, or 2.7x; ollama 35.9 — identical to single stream.

So ollama looks like it can't batch at all. Set `OLLAMA_NUM_PARALLEL` to 4 and run it again, and total throughput jumps straight to 96.2, level with llama-server.

**So "three times worse at concurrency" is a default-value problem, not an engine problem.** ollama opens a single parallel slot by default and queues the four requests — each one's latency is perfectly normal, they just run one after another. That default makes sense on a single-user machine (it doesn't fight for memory) and is a trap for anyone running it as a service, and it never throws an error. It only shows up when you look at total throughput.

## Custom kernels: the README says 30x, I measured 1%

![Before and after the kernel](/images/omlx/fig3.png)

omlx has one path that's off by default: compiling its own Metal kernels. According to the README, the fused DSA prefill for GLM-5.2 is roughly 30x faster with them.

So I compiled it. A full Xcode install wasn't enough on this machine — the Metal compiler is a separate component now and has to be downloaded on its own:

```
xcodebuild -downloadComponent MetalToolchain
```

Then `brew reinstall --with-custom-kernel`, which compiles for nine minutes. Retested afterwards: single stream 39.3 → 39.7, concurrency 118.7 → 121.7.

Single stream gained 1.0%, concurrency 2.5% — basically at the edge of noise. The reason is clear enough: that 30x targets the attention structure of specific large models (DSA). A 4B dense model takes the ordinary path and never touches it.

**That's not a false claim, but it's easy to misread.** If you go in expecting "install a kernel, get 30x," you'll be disappointed. If your model happens to be one of those few, it might be the real thing.

## Three traps

![Three traps](/images/omlx/fig4.png)

**It won't eat GGUF.** The model directory must contain `config.json` and `*.safetensors`, and the directory name is the model ID. I dropped the GGUF I had into it first, and it couldn't even find the model — `/v1/models` returned an empty list.

**The memory guard rejects requests outright.** With llama-server and ollama still running on the machine, omlx returned 400:

```
Prefill would require ~2.54 GB peak (current 2.54 GB + KV+SDPA 2.89 MB)
but the prefill limit is 2.33 GB
```

That's not an OOM. It decides during preflight not to depart, and the log lists three ways out: close the other apps, set the memory guard to aggressive, or shorten the context. On a 16 GB machine this design is very sensible — macOS caps Metal at 11.8 GB, and omlx puts its own dynamic ceiling below that.

**No thinking by default.** Same Qwen3-4B: ollama and llama-server spend all 256 tokens on chain-of-thought by default, not one character of actual answer, while omlx's MLX template has it switched off. When you're comparing speed you have to level this first, otherwise you're comparing templates, not engines.

## So where is its advantage, actually

On this round — one machine, short conversations — omlx is a tenth faster and about a quarter better under concurrency. That's not enough to make anyone move.

What's genuinely different is the part I can't fully verify on this machine. Per the omlx README: the cache has two tiers, hot (memory) and cold (SSD), with block-level management, prefix sharing, copy-on-write, and old KV still reusable after the context changes mid-conversation; on top of that, the memory guard, multi-Mac distribution, and MCP integration.

None of that exists in ollama, and all of it only pays off when you spend a long session talking to an entire codebase. Short conversations can't measure it, and I don't have a reproducible experiment for it either — I fired the same 3,600-character prefix in three times and the three engines contradicted each other (ollama got slower on the second run; llama-server broke the moment it switched slots), which tells you the cache keys and slot policies aren't remotely the same thing. That data can't support a conclusion, so it stays out of the results.

## Which one, when

- **You just want a local model on a Mac, wired into your IDE**: ollama is less work, has the fullest model library, and installs in under a minute.
- **You're building a service for several clients**: llama-server or omlx — but turn ollama's `NUM_PARALLEL` up before you compare.
- **Your model is a larger MoE, or has an unusual attention structure**: omlx's custom kernels are worth trying. That's its home turf.
- **16 GB with a pile of other things open**: omlx's memory guard will protect you, and it will also block you. Go in expecting that.

## Boundaries

I only tested the Qwen3-4B tier: one machine, short context, `max_tokens=256`, four concurrent requests. Larger models, long context, and real multi-turn coding sessions are all untested; MoE and DSA-style structures are untested too, so the 30x figure is neither confirmed nor refuted — it just doesn't hold for a 4B dense model.

omlx is `0.8.6rc1`, an rc build, so behavior and defaults can both change. The memory figures aren't apples to apples either: ollama reports 2.96 GB of VRAM, llama-server 3.03 GB RSS, and omlx's 2.74 GB is process RSS — MLX weights live in unified memory, so RSS systematically undercounts. Those three lines cannot be subtracted from each other.
