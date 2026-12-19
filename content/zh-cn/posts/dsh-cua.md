---
title: "让 AI 用我的鼠标，先过几道关？"
date: 2026-12-15T20:27:55+08:00
draft: false
categories: ["公众号"]
tags: ["AI Agent", "DeepSeek", "Computer Use"]
summary: "dsh 0.3.0-rc.2 把自动电脑操作做成一个插件开关。从点开关到让 CUA 真的去点计算器，中间过了四道关：开关、系统权限、应用级授权、会话锁屏。CUA 端到端跑通时算出 7 × 8 = 56。"
cover:
    image: "/images/dsh-cua/cover.png"
    alt: "让 AI 用我的鼠标，先过几道关？"
    relative: false
---

12 月 14 日，DeepSeek 的公众号发了 V4.1-Flash-1214 的更新说明。全文里只有一句提到自己家的客户端：自动电脑操作（CUA）能力在 DeepSeek Harness 里也能用，**需升级至 0.3.0-rc2 版本**。

同一天 rc.2 上线。升级之后打开插件页，第一个跳出来的不是模型能力，是一张权限清单。

![从开关到鼠标，四道关都过了](/images/dsh-cua/fig1.png)

## 官方这次改了什么

V4.1-Flash-1214 用英伟达 GPU 和昇腾 950DT 联合训练，网页端、App、API 同时切到新模型，API 调用方式不变。公告里说新版在性能—耗时上做了帕累托改进，靠的是并行工具调用——总输出长度相近，模型等待工具返回的次数和时间压下去了。基准是 DeepSWE v1.1 和 Terminal-Bench 4.1，Coding 和长程任务两头。

CUA 是这次重点强化的能力。用法写得很直白：给权限、给指令，模型在后台用电脑、读屏幕、替你把事做完。演示有四个：在 Codex 里按需求逛电商、比评论、问客服、加购物车；在 DSH 里按简历筛选岗位、注册、填表；用 Blender 给一张室内照片建模、再用 PS 做海报；在 DSH 里换 PPT 主题、逐页加动效。

支持这套能力的框架列了四个：DeepSeek Harness（就是那句 0.3.0-rc2）、Codex、Claude Code、OpenCode。后端也能换——DSH CUA、Trycua、Codex CUA 都适配了，配置方法在官方 API 文档的「自动电脑操作」一节。

## rc.2 自己几乎只改了一件事

翻 release notes 内容很短。新增一条：自动电脑操作可在插件页的「内置插件配置」中开启。修复三条，其中两条绕不开签名——**「针对经 NPM 发布的 Computer Use 辅助程序进行签名」**；再一条是兼容旧 profile 里弃用的 `agents` 配置导致的启动失败；还剩一条会话面板的展开行为。

附加一个模板：cua-mcp，用 `dsh --profile cua-mcp` 直接启动。

所以这版是专门给 CUA 铺路的。把「开关」放进界面，把「辅助程序」签好名，把「独立用」的 MCP 入口也给了。

## 开关藏在插件页的内置配置里

插件页往下翻，Built-in plugin settings 区域里多了一行。描述只有一句：「Allow the agent to directly control applications on your computer.」

开关是关的。打开之后弹一个框，标题就把路堵上了：

> Set up computer use before use
> Computer use is enabled and requires Accessibility and Screen Recording permissions to run. Open the plugin details to finish setup.

只有两个按钮：Later 和 Open settings。点 Open settings 进详情页。

![打开开关后弹出的提示](/images/dsh-cua/cua-on.png)

## 打开之后，先要权限

详情页里明说：Computer use requires the following system permissions to run。两项，各带一个 Request permission 按钮。

Accessibility：允许 DSH Computer Use.app 读取界面内容、点击、打字。Screen Recording：允许它截取所选应用的窗口。

第一次点 Accessibility 那行 Request permission，页面上按钮没有变成「已授权」，倒是把系统设置拉起来了。授权要在 macOS 的系统设置里手动勾选，CUA 自己没法替你点同意。把两项都勾上、再回来点一次 Screen Recording 的 Request permission，详情页两行才都变成 Allowed。

![两项系统权限都变成 Allowed](/images/dsh-cua/cua-perms-allowed.png)

再往下有一块 Preferences。一个开关，文案是「Allow requests to use the system mouse and keyboard」，旁边一行小字先讲清楚：让 agent 在会话中请求控制鼠标键盘，**每个会话仍然需要一次人工批准**。这个开关到现在都关着。

最下面 Saved application permissions，一行「No saved application permissions.」——什么都没存。

## 权限给齐之后，卡在「同意」这一层

![cua-mcp 自报能力与一次同意报错](/images/dsh-cua/fig2.png)

rc.2 带的 cua-mcp 模板很轻，一个 bundle、220 KB，不依赖网页界面。`dsh --profile cua-mcp` 启动之后是一个 stdio MCP 服务器，serverInfo 是 `dsh_cua 0.3.0-rc.2`，只暴露 3 个工具：

```
cua_get_api_reference   # 先调它拿完整 cua API 参考（原文说：不先调就会猜错 API）
cua_run_code            # 在持久 TypeScript 环境里跑程序
cua_reset               # 清空这个连接的运行环境
```

`cua_run_code` 里先跑 `await cua.getCapabilities()`，它自报的样子是这样的：

```
accessibility: true      screenRecording: true     sessionLocked: false
systemInput: false       keyboard: ["app"]         browser: false
methods: 25 个
```

权限那两栏都是 true 了。但接着 `await cua.getApp('com.apple.calculator')`，还是抛错：

```
The connected MCP client does not support elicitation, so nobody can grant this request;
start the server with DSH_CUA_CONSENT=allow to grant application and pointer access without a human
```

系统权限是给「DSH Computer Use.app」这个二进制的；应用级授权走的是 MCP 的 elicitation，由客户端弹窗问人。实测用的 stdio 探针不会回 elicitation，所以「没人能批」。报错里直接给了出路：环境变量 `DSH_CUA_CONSENT=allow`。加上之后，getApp 放行。

还有一点：`systemInput: false`、`keyboard: ["app"]`——它没有系统级指针控制权，键盘输入只走 app 级别。

顺手看一眼应用列表，那会儿 8 个在跑：Chrome、Notes、Finder、Tailscale、Ghostty、Clash Verge、System Settings，外加 CUA 自己拉起来的 Calculator。

## 端到端：打开计算器，点 7 × 8，得到 56

![CUA 端到端：计算器 7 × 8 = 56](/images/dsh-cua/fig3.png)

拿计算器做了一次不依赖模型的机械动作。四步：

1. `cua.getApp('com.apple.calculator')`——没启动的 app 会被隐式拉起，窗口 230×408，落在 (510, 495)。
2. `app.getAccessibilityTree(windowId)`——读出 25 个 AXButton，其中 `7` 是 `[6]`，`Multiply` 是 `[9]`，`8` 是 `[7]`，`Equals` 是 `[21]`。
3. `app.invoke(id)` 四次——四个返回都是 `dispatched: true`。
4. 再读一次树：`AXStaticText "Edit field" = "56"`，`"Last Expression" = "7 × 8"`。`win.getScreenshot()` 拿回 230×408 的 PNG，就是左边这张。

全程没有 `activate()`、没有移动真实鼠标，走的是 AX 的 invoke——后台完成，不抢窗口焦点。Preferences 里那个「键鼠授权」的开头一直关着，也没拦住这一轮。

一个会撞上的小坑：Finder 没有打开任何窗口时，对 `com.apple.finder` 直接 `getAccessibilityTree()` 会报 `NATIVE_ERROR: Accessibility resolve window ID failed with error -25201`；有窗口的 Calculator、Chrome 都正常。

## 边界

模型那一侧没测：本机没有可用的 DeepSeek 账号去跑 V4.1-Flash-1214 的长程任务，官方那四个演示（逛电商、投简历、Blender 建模、改 PPT）一个都没复现。

这一轮验证的是 CUA 的机械能力——读树、invoke、截图、隐式拉起 app；「模型会不会自己判断该点哪个」是另一件事，得等模型接上再看。

前面还撞过一次 `SESSION_LOCKED: macOS is locked`——那是这台机器当时锁着屏。解锁之后才走到上面这些。

## 这四道关说明了什么

官方文案把 CUA 写成「给权限、给指令」两步。实际落地是：插件开关、两项系统权限（要在系统设置里手动勾）、一个可选的键鼠授权、屏幕必须解锁；程序这一侧还有 MCP 的 elicit 同意，或者手动给一个 `DSH_CUA_CONSENT=allow`。

真正决定 CUA 能不能用的，不是模型多聪明，是这些关卡有没有人愿意手动点过去。想在自己电脑上试的，先想清楚：你愿意让一个二进制拿 Accessibility 和 Screen Recording 吗？
