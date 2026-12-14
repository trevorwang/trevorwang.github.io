---
title: "审 PR 还要切浏览器吗？"
date: 2026-12-13T09:10:56+08:00
draft: false
categories: ["公众号"]
tags: ["DeepSeek", "dsh", "Code Review"]
summary: "0.3.0-rc.1 把代码评审页搬进客户端：三个列表、17 个文件 split diff、Chat 页签直接绑 PR。页面 1 秒打开，本地 4B 跑一回合 5 分钟没跑完——而这个页面默认是关的。"
cover:
    image: "/images/dsh-review/cover.png"
    alt: "审 PR 还要切浏览器吗？"
    relative: false
---

2026 年 12 月 12 日，DeepSeek Harness 出了 0.3.0-rc.1，0.3 系列第一个候选版。官方发布说明里写道，它把自 0.2.2-rc.5 以来的变更汇了一次总，其中一条是新的代码评审页：本人相关的 PR 集中在一页，页面里能直接开对话让智能体一起看。

我把 rc.1 装到独立目录，从开启开关到跑完一个真实 PR 的审阅流程，全走了一遍。这篇写这个页面实际长什么样，以及它在哪些地方仍然要求你自己看着办。

## 它默认是关的

![审一个 PR，动作被搬到了哪儿](/images/dsh-review/fig1.png)

装上之后左侧导航里没有「Code review」。要去插件页，Experimental plugins 分组里找到 Change requests & worktrees，把开关打开，导航才多出这一行。

![插件页里的实验插件开关](/images/dsh-review/shot-plugins.png)

图里是打开之后的状态。同一屏上还能看到别的实验开关：Computer use 关着、Voice input 和 Read aloud 开着、Custom plugin indexes 关着——这一排都是逐个自己决定的，没有「一键全开」。

这个组合包带的不只是页面，还有模型的工作树工具（`enter_worktree` / `exit_worktree`）——开关一开，模型的工具清单也变了。所以它不是「装个 UI 插件」那么轻。

前提是宿主机上 `gh` 已经登录。GitHub 的状态全靠它读，没登录的时候面板会直接把 `gh auth login --hostname <host>` 这行命令甩给你。

## 页面是三个列表加一个搜索框

![三个列表与真实 PR 详情](/images/dsh-review/shot-list.png)

左边一列分成待我评审、我创建的、与我有关，各自带计数。中间是列表，右边是详情。

我的三个列表都是 0，第一眼像坏了。实际上页面默认只列 open 的变更请求，而 `gh` 权限下我能看到的两个 PR（kmp-shop 的 #6 和 #7）都已经合并或关闭了。把 PR 链接粘进搜索框回车，直接就能打开——这也是它设计里写明的一条入口。

页面底部还挂了一条报错：`Couldn't read the list on gitlab.com: glab could not start: spawn glab EACCES`。这台机器没装 glab，所以 GitLab 那一侧读不到。GitHub 侧正常。这个报错位置本身就是信息：页面是双平台统一读的，缺哪个平台的命令行工具，它就在那个平台下单独挂一条，并且带一个「前往配置」。

## 打开一个真实 PR：#7，17 个文件

![概要页签：状态栏与动态](/images/dsh-review/shot-summary.png)

顶部一行是状态、仓库和编号、标题；下面一行是作者、创建和更新时间、分支方向（`feat/keep-signin → dev`）。

三个页签：Summary、Changes +159 −82、Chat。

Summary 里是描述和动态，右侧一条状态栏写着 Closed · 6 个月。这个 PR 没有描述，动态只有两条：提交 `e530697` 和它的关闭事件。底下是评论框，写着 Posts to GitHub · Markdown supported——在这里发的评论会真的发到 GitHub 上去。

Changes 页签是我觉得做得最像回事的地方：左边文件树按目录折叠，右侧 split diff，顶部能按 Interface / Implementation / Tests 过滤，每个文件右边有 Viewed 勾选框和 +N −N，右上角是 All commits 下拉、Submit review 和跳回 GitHub 的图标。17 个文件全是 Kotlin 和配置文件，读完一屏就能判断「这个 PR 改了鉴权存储」——不用去浏览器里点开逐个文件。

![Changes 页签：17 个文件、+159 −82](/images/dsh-review/shot-diff.png)

顶部一行信息挺密：All / Interface / Implementation / Tests 四个过滤、All 17 files 下拉、`0 / 17 viewed` 的进度、+159 −82 的总量、Hide test files 开关。左边文件树带每个文件的增删数，右边 split diff 里改动行是红绿底——上到下就是 `settings.local.json` 到 `TokenStorage` 那一串鉴权相关文件。

## 从 PR 直接开会话：注入的是那一行

![会话、右栏的变更请求卡片与用量](/images/dsh-review/shot-chat2.png)

Chat 页签里不是一个普通的输入框，是「Review kmp-shop #7」——一个已经绑定这个 PR 的会话。输入框里自带 `#7` 的引用，上面三个提示：审这个变更请求、检出并跑相关测试、解释失败的检查。

发出去的第一条消息，会话里会多一行注入的上下文：

```
Change request #7: feat: keeep signin state
https://github.com/trevorwang/kmp-shop/pull/7
```

同时左侧栏里出现一条新会话，标题就是「Change request #7: feat…」，带 PR 标记。点 Open in main view，回到主界面，右侧栏多出一张「Change requests」卡，写着 #7、Closed、+159 −82。

也就是说：PR 这个对象在三个位置是同一个东西——评审页的列表项、会话的绑定关系、右栏的资源卡片。这是这次改动真正的结构，不是加了个页面。

## 页面很快，慢的是模型

![这台机器上的实测数字](/images/dsh-review/fig2.png)

在这台 M4 / 16 GB 上，页面部分的体验都很快：粘贴链接到详情渲染完成大约 1 秒；17 个文件的 diff 只闪了一下骨架屏；点 Changes 也不卡。

慢的地方在回合里。我用本机 ollama 的 qwen3:4b 当模型：

- 让它回一句「收到」，8 秒完成，用量 2.2K token；
- 让它看文件列表列出改了哪些 Kotlin 文件，5 分钟还在跑，`1 turns 1 steps`、3.1K token、32 tok/s，最后我手动停了。

32 tok/s 这个数和之前单独测 ollama 跑同一个模型是能对上的（那边 35.8）。所以慢不是页面的锅，是模型在这种需要读上下文、可能还要调工具的任务上力不从心。官方推荐的模型上应该不是这个样子，但这一条我没法替他验证——我手上没有能登录的 DeepSeek 账号。

## 配置项里能看出设计取舍

![三个旋钮，一条深链](/images/dsh-review/fig3.png)

据它的说明文档，几个参数是暴露给用户的：`reviewListIntervalMs` 控制同一台主机多久重读一次列表，`reviewPageSize` 控制每台主机每种状态读多少条，`reviewMaxBackoffMs` 控制读失败后的重试退避上限。右栏那个资源标签也接受 `dsh-resource://forge-review/<URL>` 形式的地址，可以不经过列表直接打开一个变更请求。

顺手把配置层也数了一遍：web profile 下 standard 31 个插件、chat 6 个、ptc 31 个、minimal 10 个、cordis 41 个。cordis 比 standard 多 10 个，折算下来多 32%——「页面里能看到什么」取决于你开的是哪一档、装了哪些包。

## 边界

GitLab 那半边没测到，机器上没有 glab，只看到它报的错。多人评审场景也没构造——待我评审那一列始终是 0，我没有第二个账号来发 review request。

检查失败、合并冲突这些状态，我手上的两个 PR 都已经结束，状态标签显示的是「Closed」，看不到检查失败的红叉长什么样。

还有一个不能省的前提：这套页面要求 `gh` 在宿主机上登录。多账号、企业主机这些情况，得自己去插件页的 hosts 里配。

至于值不值：如果你每天要审自己的 PR，或者要在 PR 上问智能体「这里为什么这么改」，把浏览器那四次切换压成一次点击是实打实的。如果你只是偶尔看一下，装它的成本（一个需要重启的组合包、外加 gh 登录状态）可能比重开浏览器高。
