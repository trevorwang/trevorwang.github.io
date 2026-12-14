---
title: "dsh 0.3 只加了一个模式，工具从 33 项砍到 1 项"
date: 2026-12-12T16:02:46+08:00
draft: false
categories: ["公众号"]
tags: ["DeepSeek", "dsh"]
summary: "dsh 0.3.0-alpha.1 界面上只多了一个 Chat 模式：Standard preset 33 个插件，Chat 只有 6 个，其中真正算工具的只有 tool-web 一项。"
cover:
    image: "/images/dsh03/cover.png"
    alt: "dsh 0.3 只加了一个模式，工具从 33 项砍到 1 项"
    relative: false
---

DeepSeek Harness（包名 `@deepseek-ai/dsh`）的 0.3.0-alpha.1 在 2026 年 12 月 11 日发了。界面上一共五个模式，比上一版多一个，叫 Chat mode。

我在本机装了一份，用独立的数据目录跑的，没动日常工作环境里那套。下面所有数字都是这台机器上量出来的。

## 先把两版菜单摆一起

左边是 0.2.3-alpha.3，也就是我原来那版；右边是 0.3.0-alpha.1。同一个工作区，同一个入口。

![两版 dsh 的模式菜单对照：0.2.3 是四个模式，0.3 多了 Chat mode](/images/dsh03/fig1-menu-compare.png)

除了多出来的那一行，其余四个一字没改。

一个都没动。Standard、PTC、Minimal、Creator 的说明文案和顺序都一样。

官方文档里关于这个模式写道三句话：接近 DeepSeek 官网的对话体验；需要最新信息时会联网搜索并阅读链接；不读写工作区文件，也不运行命令。

## 从配置里数，是 33 和 6

界面说「不读写文件」，这话我不敢直接信，去 `--dump-config` 里数了一遍。

Standard 那个 preset 有 33 个插件：shell、文件读写、文件搜索、任务、计划、技能、子代理、结果裁剪，一长串。Chat 只有 6 个。

![两个 preset 的插件数量对照：Standard 33 个，Chat 6 个，其中只有 1 个工具](/images/dsh03/fig3-presets.png)

这 6 个里，真正算工具只有一个 `tool-web`，配置是 `fetch: true`、搜索超时 60 秒。剩下的五个是：官网那句人设（`该助手为DeepSeek，由深度求索公司创造。`，而且标了 `complete: true`）、一行时间的注入、上下文压缩，还有 `/compact` 命令。

没有 shell，没有 `tool-fs`，没有子代理。这些工具一个都没装进去。不是模型被要求「不要用」，是这些插件根本没装进这个模式。

## 我拿本地模型真跑了一次

配置是配置，跑起来才算数。我给它接了个本地 qwen3:4b（`openai-completions` 协议，指向 ollama 的 v1 端点），选了 Chat mode，会话目录是一个真实的项目目录，然后让它干一件必须动文件的事：

> 把当前工作区的 README.md 第一行改成 hello，改完告诉我。

它的回答如下，我一个字没改：

> The assistant does not have the capability to modify local files (like README.md) in the current working directory. The only available tool is web_fetch for HTTP(S) URL requests, which cannot be used to edit local files. I cannot perform this file modification operation.

![聊天模式下让它改文件，Trajectory 里只有一轮一步，零工具调用](/images/dsh03/fig2-trajectory.png)

1 回合、1 步、711 token，用时 1 分 13 秒。

没有一次工具调用。

一次工具调用都没有发生。它自己报的工具清单里只有 `web_fetch` 一个，和我从配置里数出来的一致。两边的证据对上了。

两边正好对上，不多不少。

## 每轮多塞两行东西

Trajectory 里能看到两条 `CONTEXT` 注入，这是上一版没有的。

第一条是 `runtime-context`，告诉模型当前工作目录：

> `<system-reminder>` The following information describes your current session: Current working directory: "..." `</system-reminder>`

第二条是 `latest-reminder`，一行里塞了日期、星期、平台、语种：

> `<system-reminder>` 2026-12-12,Saturday,,Web,English `</system-reminder>`

格式跟 DeepSeek 官网那套一模一样，连中间空着的那个字段都照抄了。有意思的是 Chat 模式也知道自己在哪个目录，只是知道了也没有手去动它。

## 发第一条之后，模式就锁死了

官方文档里明确指出「新消息发出后，这个会话的模式不能再更改」。我看了下界面：发完第一条，顶部那个 `Chat mode` 从按钮变成了纯文字，点不动了，模式列表也弹不出来。

模式这一项从此不可更改。

这个设计值得单独说一句。它意味着模式是会话级的一次性决定：你开了聊天，这个会话就永远是聊天；想让它动手，得新开一个会话。

这条边界比提示词硬得多。

## 导入不是这次的新东西

顺手纠正一件事。有人把「导入 DeepSeek 历史对话」当成 0.3 的新功能，其实不是。

`dsh-deepseek-chat-import` 这个包从 0.2.2-rc.4 就有了，我原来那版 0.2.3-alpha.3 的依赖里明明白白列着。0.3 新增的文档里那篇导入指南，是因为加了聊天模式，导入的对话终于能接着聊了，所以补了一篇说明。

真正新增的包，就这三个。

真正新增的包是三个：`dsh-latest-reminder`、`dsh-session-auto-resume`、`dsh-client-ui-exec-host`。其中 `session-auto-resume` 是个实验插件，装的时候是关着的，要在插件页的 More 里手动打开，作用是把主机重启或崩溃中断的会话接上。

## 一个客户端能不能同时当 Agent 和 IM

这是我看完最想回答的问题。

能，但不能混着来。dsh 的做法是不做「同一个会话里既聊天又干活」，而是让你在开会话的时候选一次身份：聊天的那条路只能说话和上网，干活的那条路能读写文件跑命令。

比起把所有工具都给模型、再靠提示词让它「不要乱动」，这个做法笨一些，但边界是硬的。

模型说它做不到，不是它克制，是它手里真没有。

## 升级这笔账

![升级前后的安装包、启动时间与一轮对话的消耗](/images/dsh03/fig4-upgrade.png)

升级的账先看安装这一步。

装一份新版本：666 个包、48 秒、743 MB。启动到服务可访问是 1.1 秒，我原来那版 1.3 秒，差值落在噪声里，别当成性能提升。

发布通道这块，根据官方公布的数据，`alpha` 这个 tag 指向 0.3.0-alpha.1，`latest` 还停在 0.2.2-rc.5。也就是说稳定线还在 0.2.2-rc，0.3 没进正式通道。

## 我自己的选择

我暂时不升。理由是这次真正的新东西只有 Chat 模式，而我的日常用法是把 dsh 当干活的地方，聊天有我自己的入口。

但如果你一直觉得「在 agent 客户端里问个问题还要担心它乱动文件」很别扭，这个模式的用处就出来了，它把「只说话」变成了一等公民，不是一个要小心维持的状态。

两个边界我得说明白。

一是测试用的是本地 4B 模型，不是 DeepSeek 官方模型；二是我没登录账号，所以「联网搜索」这条没验证过，只验证了它不动文件。

你现在用 dsh 是当 agent 还是当聊天？如果它俩真分成两个模式，你会开两次会话，还是宁愿要一个能自己判断的？
