---
title: "TinyASR 实测：36 MB 的中文语音模型，输给了自己的用户"
date: 2026-12-26T07:48:04+08:00
draft: false
categories: ["公众号"]
tags: ["TinyASR", "语音识别", "Rust"]
summary: "36 MB 的 TinyASR 比 whisper 快 4 到 8 倍、内存省 5 倍，但几秒的短句它整句丢；本机实测 8 条语音对照与两条链的账。"
cover:
    image: "/images/tinyasr/cover.png"
    alt: "TinyASR 实测：36 MB 的中文语音模型，输给了自己的用户"
    relative: false
---

12 月 26 日早上，我装了一个叫 TinyASR 的东西，想把本机转语音的 whisper 换掉。

理由很直白：whisper large-v3-turbo 1.55 GB，在这台 M4 上转一条 4 秒的语音要 1.5 到 2.8 秒。TinyASR 的中文包 36 MB，同一条语音 0.3 秒出结果，快 4 到 8 倍。

跑完第一批对比，我差点就得出「换掉它」的结论。再拿四条真实语音测了一遍，两个都翻车，翻的方式还不一样。

## 装它只花了两分钟

`uv tool install --python 3.12 --no-build tinyasr`，几秒钟装好；再敲一条 `tinyasr transcribe` 就能用。第一次带 `--model zh` 会自动下两个文件：37,248,441 字节的识别模型和 1.9 MB 的 Silero VAD。

模型按语言分包，`tinyasr models` 列出 40 来个：中文单独包（zh），粤语另一个（yue），英文没有单包，在 `en-es-it-pt` 这类多语包里。版本号是格式代号（TZF7），不是权重版本，认校验和。

CLI 有 `transcribe` 和 `stream` 两个子命令。`stream` 读 stdin 的 16 kHz 单声道 PCM，一条会话上限 5 分钟。文件转写会把整段读进内存，也不吃 URL。

## 同一批语音，两条链差在哪

![本机实测：四条真实语音、一条拼接长音频，TinyASR zh 与 whisper large-v3-turbo 的耗时、内存与输出对照](/images/tinyasr/fig1.png)

样本是飞书缓存的 8 条语音，加一条 107 秒的拼接音频。最直观的是这条 3.2 秒的：whisper large-v3-turbo 花 2.77 秒，给的是「好,做完这段视频给我。」；TinyASR zh 花 0.29 秒，给的是「啊，做完整的视频给我。」

都是错的，错的还不是一个字。那条 10.8 秒的也是两条各对一半：whisper 写成「张行哥」，TinyASR 写成「教堂哥」，原话里的那个称呼谁也没抓住。

让我停下来的是三条 4 秒左右的短句。一条 whisper 听成「好危险」、TinyASR 听成「保留一下」；另一条 whisper 给的「改成第二章试一下」被 TinyASR 听成「20%都是那个」；还有一条是「同步一下到知识库和博客」，whisper 听成「重播一下」，TinyASR 把「知识库」听成「芝士国」。

第二条是整句丢。TinyASR 在 1.44 秒之后才开始吐出「20%」，前 1.4 秒没识别，整句话的意思完全反了；同一个音频给 whisper，三秒内就对了。第三条两边各错一处，谁也没全对。拼接长音频（107 秒）它反而稳：whisper 7.11 秒、TinyASR 3.76 秒（默认单线程 6.41 秒），两边内容都基本对得上。

## 内存：2.0 GB 对 372 MB

![两条链的本机实测数字：模型体积、峰值内存、实时倍数与一次转写耗时](/images/tinyasr/fig2.png)

内存按 `/usr/bin/time -l` 的 maximum resident set size 量，含解码依赖：whisper-cli 2.0 GB，TinyASR 372 MB。实时倍数按 107 秒音频算，whisper 约 15×，TinyASR 4 线程约 28×。

官方 README 写的是 Apple Silicon 155×（M5 Pro，4 线程），这台 M4 复现不出来。差的那截可能来自官方没有公开的测试条件，也可能是我垫的这条中文语音对它更吃力。

## 三个绕不过去的细节

![TinyASR 的三个坑：默认繁体、要显式 zh-Hans、没有 prompt 注入入口](/images/tinyasr/fig3.png)

`--model zh` 不带 `--language` 时自动判成 `zh-Hant`，输出繁体；传 `--language zh` 直接报错，模型只认 `zh-Hans` 和 `zh-Hant`。它也没有 whisper 那种 prompt 机制，本机 `stt-whisper` 链靠 prompt 加纠错表掰回专有名词，它没有对应入口。

流式也不是真流式：CLI 只收 stdin 的裸 PCM，自己录麦得自己接。想给它加热词表得自己在外面套一层替换。三条都能绕，但绕完就不比自己写一层薄壳省事了。

## 许可证是 GPL-3.0

README 里写着：库和模型文件都是 GPL-3.0-or-later，把库和模型打进 App 发布（不管商用还是非商用），得开源自己的应用代码。自用没问题，做产品前得先想清楚。

## 它适合什么，不适合什么

![TinyASR 的定位对照：适合离线快速草稿、长音频、多语种识别；不适合短句指令、专有名词密集的中文、要商业闭源打包](/images/tinyasr/fig4.png)

当「本地快速草稿」用，它成立：启动 0.3 秒，36 MB 的模型能塞进任何地方，107 秒音频不到 4 秒。用 macOS 的 `say` 生成一句 6.9 秒的英文，它也逐字对上了。还有一条 7 秒的语音，whisper 把「同步」听成「重播」、TinyASR 反而逐字对了，连句读和英文大小写都对。

拿它替换语音指令链路，不成立。指令只有几秒、信息密度高、一个字错整句偏，而它恰好在这类短句上最不稳。

我的结论是留着当旁路：whisper 出稿，TinyASR 跑同一个文件，两边差异大就标出来复核。两边同时错、错得还不一样的样本，比单跑一条有价值。仓库是 `dkaraush/tinyasr`，2026 年 11 月 9 日建的，现在 586 星，12 月 23 日还在更新，让它再迭代几个月。

你本机现在跑的是哪套语音转写？如果有个 36 MB 的东西替你干，你会在意它偶尔整句错吗？
