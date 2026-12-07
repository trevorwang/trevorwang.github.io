---
title: "MCP 修了 32 个洞，5 个能跑对方的命令"
date: 2026-12-07T08:10:59+08:00
draft: false
categories: ["公众号"]
tags: ["MCP", "安全", "AI Agent"]
summary: "MCP v2.7.0 一次修了 32 条安全公告，5 个 critical 全在 mcp-server-git，病根都是「仓库内容决定执行哪个程序」；而这 32 条没有 CVE 编号，扫描工具一声不响。"
cover:
    image: "/images/mcp-32/cover.png"
    alt: "MCP 修了 32 个洞，5 个能跑对方的命令"
    relative: false
---

我先把数字摆出来，因为它比我说的任何话都有说服力。

2026 年 12 月 5 日 09:05 UTC，Model Context Protocol（MCP）的官方仓库 `modelcontextprotocol/servers` 发了 v2.7.0。这个版本不带功能，只带修：**32 条安全公告，5 个 critical、11 个 high、9 个 medium、7 个 low**。

官方发布说明里写道一句话，我得单独抄出来：「earlier versions remain affected」。意思是之前的版本还带着洞，你不升，洞就在原地。

这不是某个 server 写崩了，是「把仓库内容当执行源」这个模式，在 agent 场景下集体爆雷。

## 一次修 32 条，修的是哪些包

受影响的是官方参考实现，也就是绝大多数团队拿来抄作业、或者直接当生产依赖的那几个。这次一共发了七个包：

![MCP v2.7.0 一次修 32 条公告，分布 5 critical、11 high、9 medium、7 low，七个包的修复版本](/images/mcp-32/fig1.png)

七个包分别是 `mcp-server-git`、`mcp-server-fetch`、`mcp-server-time`、`server-filesystem`、`server-memory`、`server-everything`、`server-sequential-thinking`。最后两个最容易被漏掉，它们也是这次一起发的。

还有个细节值得留意：这 32 条公告**全都没有 CVE 编号**。我照着发布说明里的公告编号逐条点开公告页，页面写道「No known CVE」，CVE 那一栏是空的。技术细节和复现步骤只发给了维护者，所以你在 NVD 里搜不到，`pip-audit` 和 Dependabot 这次大概率一声没响。

靠扫描工具兜底的人，这次是空手。

## 五个 critical 是同一种病

我把官方发布说明里的摘要逐条摘出来，5 条摊开看，指向的是同一个设计缺陷：**Git 允许仓库自己的配置文件决定执行哪个程序**。而 `mcp-server-git` 的职责，恰恰是让 agent 去操作一个可能来自别人的仓库。

- `GHSA-3r4g-w7c3-fqrx`（CWE-78）：`git_merge` 和 `git_branch` 会执行仓库里 `.git/config` 指定的 `gpg.program`。仓库说用什么签名程序，服务器就真去执行什么。
- `GHSA-72h3-v69g-xwxj`：`git_add` 在 gitlink mode 不是 `160000` 时，会执行 submodule 的 filter 命令。
- `GHSA-crwj-9h86-9238`：无法展开的 sparse index，会让 submodule filter driver 跑起来。
- `GHSA-pjvq-3c9r-6h2q`（CWE-436）：硬化逻辑 `harden_repo` 忽略了 `core.worktree`，仓库自定义的 filter 照样执行。这条最典型，防护写了，但没想到攻击者能改「仓库根在哪」。
- `GHSA-xg98-h8vw-5545`：用 `--repository` 参数时，检查的是 bare repo，实际跑的是隐藏 `.git` 里的 filter。

![五个 critical 全在 mcp-server-git，触发点不同但病根相同](/images/mcp-32/fig2.png)

一句话总结这五条：**你 clone 了一个恶意仓库，agent 只是看了一眼，你的机器就执行了对方的命令。**

这就是 MCP 的核心悖论。文件系统、git、fetch 这些 server 存在的意义，就是让模型接触不受信任的输入，而受信任的执行环境，又和这些输入共享同一个进程、同一个用户、同一块磁盘。

## 圈地那块，本身也不牢

剩下 27 条里，大部分是沙箱逃逸，说明「用 `--repository`、`--read-only-dir` 圈一块地」这套隔离思路自己就有洞。

- `GHSA-c3ph-h254-3cg4`：hooks 目录的符号链接豁免，让 `git_merge` 能写到 `--repository` 之外
- `GHSA-v8h9-x96f-6g9w`：`git_checkout` 借工作区里的 `.git` 符号链接写到仓库外
- `GHSA-m7x8-g56j-mf4q`：硬链接的 reflog 逃出仓库限制
- `GHSA-74fx-4rhc-wgcp`：大小写不敏感挂载上，`--read-only-dir` 被绕过
- `GHSA-wvx6-97c6-mr3g`：`move_file` 配合中间符号链接绕过只读目录
- `GHSA-q89q-hqvh-9586`：`core.attributesFile` 让仓库泄露 `--repository` 外文件的部分内容

![剩下 27 条里的符号链接与只读目录绕过](/images/mcp-32/fig3.png)

还有两条说明攻击者连 Git 的版本特性都在用。

`GHSA-j4hr-p3xr-v32q`：Git 2.54+ 的 config-based hooks，在 `git_status` 时就能触发程序执行，绕过了原有的 hook 硬化。

`GHSA-vv37-2wgg-9rq6`：某条 git 命令自己创建的 include 文件里定义的 filter，会被这条命令的子进程执行，等于自己给自己下毒。

fetch 和 filesystem 那边是老派的 DoS 与信息泄露：小页面在转 Markdown 时把服务器 OOM、robots.txt 的 User-agent 分组导致二次方内存爆炸。还有几条 low 级别的也不体面，punycode 字符集能让服务器卡 16 分钟。

## 我查了自己这台机器

看完公告，我做的第一件事是查自己有没有暴露。机器是 Mac mini，日常跑两个 agent 客户端。

查了四处：`pip list` 里没有 `mcp-server-*`，`npm ls -g` 只有一个 `mcporter@0.7.3` 且 `mcporter list` 回的是「No MCP servers configured」，`uv tool list` 空的，dsh 的配置文件里也没挂 MCP。

结论是零。我一个受影响的 server 都没装。

![本机四处排查结果：pip、npm、mcporter、uv、dsh 全都没有受影响的 MCP server](/images/mcp-32/fig4.png)

这个结果不值得高兴，它说明我安全是因为运气，不是因为有防线。我根本没做任何评估，只是碰巧还没装。你如果装了 filesystem 或 git server，现在该做的第一件事是查版本，不是查日志。

## mcpfs 把攻击面又推远了一步

12 月 1 日 OpenAI 开源了 `mcpfs`，一个 Rust 程序，把 MCP server 挂成只读 Linux 文件系统。它能把 `tools/` 下的工具变成可执行脚本，`resources/` 变成文件，本地走 FUSE 挂载，也可以走 vhost-user virtio-fs 挂进虚拟机。

README 里官方写道：**developer demo and is not production ready**，还加了一句只在你信任的 server 上用。

把它和上面那批洞放一起看，结论不太舒服：

1. 过去 agent 调 MCP 是发一条 JSON-RPC，现在可以把对方的工具当命令跑，`ls tools/` 就能看到全部攻击面
2. 挂载点如果是恶意 server，`tools/` 里的脚本就是对方给的，执行边界从「模型决定调不调」变成「你敲不敲这行命令」
3. 只读挂载只保护文件，不保护执行

它未必有错，但把「工具即命令」这个语义显式化之后，MCP server 的可信度问题就从模型安全变成了供应链安全。你装一个第三方 server，和你 `curl | bash` 一个脚本，风险模型已经很接近。

## 今天能做的几件事

立刻做，十五分钟内：

1. 把上面那七个包升到表里的版本，`mcp-server-git` 必须 ≥ 2026.12.5
2. 检查 `mcp.json`、`claude_desktop_config.json`、IDE 插件里的 server 命令。很多团队是在客户端配置里 `npx` 拉最新版，反而侥幸躲过，也有团队钉死了老版本，正好中招
3. 别指望 CVE 扫描，这批公告没有 CVE 编号，只能用版本比对

架构上改，这周内：

4. 给每个 server 一个容器，不和宿主共用用户、共用 home。文件系统 server 只挂真正需要的目录，且 `:ro`
5. 只读到底。`--read-only-dir` 单独用不够，上面那几条绕过已经证明了，要叠容器、只读挂载、独立用户
6. 禁用用不到的工具。git server 的 `git_add`、`git_merge`、`git_checkout`，业务用不上就别暴露给模型，工具清单越短，攻击面越小
7. agent 别碰不可信仓库。必须处理外部 PR 或第三方仓库时，放进一次性容器或 VM，跑完销毁

## 这版到底要不要处理

要，而且优先级高于大多数「看起来更严重」的事。

MCP 两岁，月 SDK 下载七亿，连接器过万。生态跑得比安全模型快，这是所有协议都要经历的阶段。但 agent 和普通库不一样：**库被投毒，坏的是你的构建；agent 被投毒，坏的是你给它的那把钥匙。**

这 32 条里没有一条需要高深利用技巧，全是配置即代码、符号链接、路径穿越这些二十年前的老套路。真正新的东西是，现在有一个不知疲倦、会主动尝试各种路径的执行者，替攻击者把老套路跑完了。

留个问题：你现在挂着几个 MCP server，都是什么版本？我这次是零，所以没事。你如果不是零，去查一眼版本号，比读完这篇更值。
