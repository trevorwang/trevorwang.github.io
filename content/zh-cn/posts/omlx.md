---
title: "2.5 万星的 omlx，比 ollama 快多少？"
date: 2026-12-09T13:24:25+08:00
draft: false
categories: ["公众号"]
tags: ["本地推理", "Apple Silicon"]
summary: "同一台 M4 / 16 GB、同一个 Qwen3-4B：omlx 39.3 tok/s，ollama 35.8，llama-server 35.2，快 9.8% 刚好一成；SSD 分页和多机分布式在这台机器上验不了。"
cover:
    image: "/images/omlx/cover.png"
    alt: "2.5 万星的 omlx，比 ollama 快多少？"
    relative: false
---

omlx 是个给 Apple Silicon 写的推理服务：连续批处理、KV 缓存分冷热两层、SSD 当二级缓存、菜单栏里管着，GitHub 上 2.5 万星。

它的卖点全在「比通用引擎更懂 Mac」这句话上。那就在同一台 M4 / 16 GB 上，拿同一个 Qwen3-4B，跟 ollama 和 llama-server 各跑一遍。

## 比的是什么

![三个引擎，同一台机器](/images/omlx/fig1.png)

同一个模型，两种权重格式是绕不过去的：ollama 和 llama-server 都吃 GGUF，omlx 只吃 MLX。所以严格说这不是「同一份权重」，是「同一个模型的两种原生格式」——这一条先摆在这儿，后面所有数字都要带着它看。

尺子是同一把：`max_tokens=256`、`temperature=0`、同一个中文 prompt，预热之后每个引擎跑 5 次取中位数。测试时间是 2026 年 12 月 9 日，三个引擎的版本就写在上图第一行。

## 单条请求，差一成

![单流与并发](/images/omlx/fig2.png)

omlx 39.3 tok/s，ollama 35.8，llama-server 35.2。

换算成百分比是快 9.8%，刚好一成。这个量级上其实不奇怪：MLX 是苹果自己的数组框架，走的算子更贴近 GPU；llama.cpp 和 ollama 用的是一套通用 GGUF 内核。真正的差别不在这，在下面。

## 并发才是分水岭，但有一半是误会

四条请求同时打进去：omlx 总吞吐 121.7 tok/s，是单条的 3.1 倍；llama-server 95.1，2.7 倍；ollama 35.9 —— 和单条一模一样。

看起来 ollama 完全不会批处理。但把 `OLLAMA_NUM_PARALLEL` 设成 4 再跑一遍，总吞吐立刻到 96.2，跟 llama-server 持平。

**所以「并发差三倍」是默认值的问题，不是引擎的问题。** ollama 默认只开一个并行槽位，四条请求排队跑——它的每条耗时都正常，只是串行。这个默认值对单人用的机器是合理的（不抢内存），对当服务用的人就是坑，而且它不会报错，只会在你看总吞吐的时候露出来。

## 自定义 kernel：官方说 30 倍，这里只有 1%

![kernel 前后对比](/images/omlx/fig3.png)

omlx 有一条默认不装的路径：编译自己的 Metal kernel。据 README 写道，GLM-5.2 的 fused DSA prefill 用 kernel 大约快 30 倍。

我把它编译了。这台机器装了完整 Xcode 还不够——Metal 编译器现在是独立组件，得单独下：

```
xcodebuild -downloadComponent MetalToolchain
```

然后 `brew reinstall --with-custom-kernel`，编译九分钟。装完再测：单流 39.3 → 39.7，并发 118.7 → 121.7。

单流只快了 1.0%、并发快了 2.5%，基本在噪声边缘。原因也清楚：那 30 倍针对的是特定大模型的注意力结构（DSA），一个 4B 的 dense 模型走的是常规路径，吃不到。

**这不算它吹牛，但确实容易误读。** 如果你奔着「装个 kernel 就快 30 倍」去，会失望；如果你的模型正好是那几款，它可能是真金。

## 三个坑

![三个坑](/images/omlx/fig4.png)

**它不吃 GGUF。** 模型目录里必须有 `config.json` 和 `*.safetensors`，目录名就是模型 ID。我一开始把手里那个 GGUF 塞进去，它连模型都发现不了，`/v1/models` 返回空列表。

**内存守卫会直接拒请求。** 机器上还开着 llama-server 和 ollama 的时候，omlx 返回 400：

```
Prefill would require ~2.54 GB peak (current 2.54 GB + KV+SDPA 2.89 MB)
but the prefill limit is 2.33 GB
```

不是 OOM，是它在预检阶段就决定不发车，日志里还列了三条出路：关掉别的应用、把内存守卫调到 aggressive、或者缩短上下文。这个设计在 16 GB 机器上很实在——macOS 的 Metal 上限是 11.8 GB，它自己又留了一道动态天花板。

**默认不思考。** 同一个 Qwen3-4B，ollama 和 llama-server 默认把 256 个 token 全花在思维链上（正文一个字都没出），omlx 的 MLX 模板默认关掉。比速度时这条必须摆平，否则比的不是引擎而是模板。

## 那它的优势到底在哪

单机短对话这一轮，omlx 快一成、并发好两成半。这个差距不足以让人搬家。

它真正不一样的地方，是我这台机器上没法完整验证的部分。据 omlx 的 README 写道，缓存分热（内存）冷（SSD）两层，块级管理、前缀共享、写时复制，上下文中途变了以后旧 KV 仍然可复用；再加上内存守卫、多 Mac 分布式、MCP 接入。

这些是 ollama 没有的东西，也是「长时间带着一整个代码库对话」才用得上的东西。短对话测不出来，我也没有一套能复现的实验来测它——我试了同一段 3600 字前缀连打三次，三个引擎的结果互相矛盾（ollama 第二次反而更慢，llama-server 换槽位就失效），说明缓存键和槽位策略根本不是一回事，这组数据不能拿来下结论，所以不写进结果。

## 什么时候用哪个

- **就想在 Mac 上跑个本地模型、接进 IDE**：ollama 更省事，模型库最全，几十秒装完。
- **要搭一个给多个客户端用的服务**：llama-server 或 omlx，但记得先把 ollama 的 `NUM_PARALLEL` 调起来再比较。
- **模型是较大的 MoE、或者注意力结构特殊**：omlx 的自定义 kernel 值得试，那是它主场的场景。
- **16 GB 且同时开着一堆东西**：omlx 的内存守卫会保护你，也会拦你，要有心理准备。

## 边界

只测了 Qwen3-4B 这一档：单机、短上下文、`max_tokens=256`、四条并发。更大的模型、长上下文、真实的多轮编码会话都没测；MoE 和 DSA 那类结构没测，所以「30 倍」既没被证实也没被推翻，只能说 4B dense 上不成立。

omlx 是 `0.8.6rc1`，rc 版本，行为和默认值都可能变。内存口径也不完全一致：ollama 报的是 2.96 GB 显存占用，llama-server 是 3.03 GB RSS，omlx 的 2.74 GB 是进程 RSS——MLX 的权重走统一内存，RSS 天然低估，这三行不能直接相减。
