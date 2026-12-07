---
title: "dsh 能把工具搬到远端，然后呢？"
date: 2026-12-06T15:30:02+08:00
draft: false
categories: ["公众号"]
tags: ["AI Agent", "DeepSeek Harness", "SSH"]
summary: "我把工具切到 SSH 那一侧跑了五个探针：read 通、write 只在选定目录内通、远端 bash 在 macOS 直接拒；不传 cwd 时围栏会放大到整个 home。"
cover:
    image: "/images/dsh-env/cover.png"
    alt: "dsh 能把工具搬到远端，然后呢？"
    relative: false
---

2026 年 12 月 5 日，DeepSeek Harness 发了 0.2.3-alpha.4，新增一个实验性插件：**Environment**。一句话说，它让 `read`、`write`、`edit`、`bash` 这些工具可以在另一台机器上执行，走 SSH，按沙箱策略管。

据官方发版报告，这个插件解决的是「让工具在远端主机上遵循沙箱策略运行」，同批还有会话续跑插件。

说明里只有一句功能描述，没有配置示例。真正能照做的只有插件 README 里那段 overlay，而那段是给 PTC 根写的。

我把它装上，用本机 sshd 当靶子跑了一遍。踩了三个坑，也摸清了这个插件到底能干什么、不能干什么。

## 先说装法：别动日常那套

这是实验插件，装坏日常 profile 要重来。我另开一套：

- alpha.4 装到独立前缀 `~/.dsh-alpha4`
- `DSH_HOME=~/.dsh-lab` 隔离出一套全新 profile
- 插件用 `--patch` 在启动时叠上去，不改 profile 文件

三行 overlay 就够，第四行那个 `node` 是我踩坑后加的。

![overlay 与切换主机的原始返回](/images/dsh-env/fig1.png)

切完之后，模型的运行时上下文变成「Tool calls now run on "lab"」。工具名不变，参数不变，只有执行的那一侧变了。

这个设计我认为是对的。不用为远端再造一套 `remote_read`，模型也不用学两套调用方式。

代价是隐含的：你看着同一个 `read`，它有时候读本机、有时候读另一台机器，只有返回路径能看出区别。

## 坑一：SSH 到的 node 版本不是你以为的那个

第一次切主机直接失败：

```
Error: Node 26.12.1 on localhost is unsupported;
expected ^24.22.3 || >=26.13.1.
code: ENVIRONMENT_SSH_NODE_UNSUPPORTED
```

![同一个 node，两个版本](/images/dsh-env/fig3.png)

同一个账户、同一台机器，交互式 shell 里 node 是 26.13.1，非交互式 SSH 却拿到 26.12.1。因为前者靠 `.zshenv` 补了 `/opt/homebrew/bin`，后者只有 `/Users/hermes/.local/bin:/usr/bin:/bin`。

远端守护进程是拿那台机器上的 node 跑的，版本不够就起不来。源码注释指出，这一行判断在 `dsh-environment-ssh` 的 `src/bootstrap.ts` 里，`satisfies(response.nodeVersion, bundle.node)` 不成立就抛 `ENVIRONMENT_SSH_NODE_UNSUPPORTED`。

修法是在 `environment-ssh` 的配置里写死路径：`node: /opt/homebrew/bin/node`。

`node` 这个字段在源码里的默认值是 `'node'`，也就是靠远端 PATH 找。默认值在国内的机器上经常踩雷——nvm、Homebrew、系统包管理器各放一份，非交互式 shell 的 PATH 又常常是三者里最弱的一份。

## 坑二：bash 在 macOS 目标机上直接拒跑

切过去之后，`read` 正常、`write` 正常，一跑 `bash` 就报：

```
Error: sandbox mode "workspace-write" is requested on a darwin daemon,
which has no usable sandbox runner; refusing to run the command unconfined.
Install bubblewrap on that host, or switch the caller to danger-full-access.
```

它宁可拒绝，也不无约束地跑。原因很实在：`workspace-write` 靠 bubblewrap 关住命令，而 bwrap 是 Linux 的东西，macOS 上没有。

插件 README 写道，这一条写在「已知限制」里：`read-only` 或 `workspace-write` 下的 bash 命令需要该主机上有可用的沙箱 runner，否则以 `SANDBOX_UNAVAILABLE` 失败，「而不是不受约束地运行」。

同一条 `hostname` 在本机跑，结果是 `mac-mini.local`，一点问题没有。所以这不是命令的问题，是目标机缺件。

我把跑法换成 `danger-full-access` 之后，远端 `bash` 就通了，代价是没有围栏。

## 坑三：不传 cwd，围栏的根就变成整个 home

这是最该小心的一处。

第一次切主机我没传 `cwd`，返回里写着在 `/Users/hermes`。然后我让它往 `/Users/hermes/.local/bin/` 写个文件，**成功了**。

因为文件围栏的根不是本地的工程目录，是你在 `change_host` 里选的那个目录；不传就退回守护进程的工作目录，也就是 home。整个 home 都在围栏里，写哪儿都算「目录内」。

换成显式指定 `cwd`，围栏立刻收紧：

![五个探针，一次问清楚](/images/dsh-env/fig2.png)

同一次会话里，写选中目录内成功，写目录外被拦，错误码 `FS_SANDBOX_DENIED`。

所以这条插件的安全边界不在插件本身，在你传的那个 cwd。

传 home 等于没围栏，传工程目录才是围栏。这个差别不会以任何提示的形式出现，两种切法的返回都写着「成功」。

## 它到底能做什么

跑完之后大致是这样一张表：

- **读**：不受围栏限制。选哪台机器，就读那台上的任意路径。
- **写**：只在选中的目录里可写。出界就拒，错误码 `FS_SANDBOX_DENIED`。
- **bash**：Linux 目标机有 bwrap 就能在 `workspace-write` 下跑；macOS 目标机要么放弃围栏，要么别用这个模式。
- **子 Agent 从本机起步**：不管父会话选了哪台机器，子级一律先在本机。
- **进过 worktree 的会话不能切主机**：本地目录语义和远端混不了，切换会被 `HOST_SWITCH_AFTER_WORKTREE` 挡住。
- **没有审批弹窗**：远端调用不问你，策略就是唯一的关卡。

最后一条值得单独说。

本机跑 `bash` 写文件时，我遇到过 `Operation not permitted` 那种系统级拦截，那是外层沙箱在管。远端调用没有这一层，只有 DSH 自己的策略在拦。

所以同一句 `write`，本机会被两层拦（系统 + DSH），远端只有一层（DSH）。数量少了，不是强了。

## 真的是走 SSH 吗

我一开始也怀疑：路径一样、文件系统一样，会不会是本地假装远端。

跑的时候在另一个终端采样 `lsof`，一次会话里有两条 ESTABLISHED：

![lsof 采样与连接成本](/images/dsh-env/fig4.png)

一条是 `ssh` 客户端，一条是 `sshd-sess`，两跳对得上。判定为真在另一侧执行。

连接成本也量了。纯 SSH 握手三次平均 0.10 秒，加上远端 node 探测是 0.19 秒。

一次会话里几十次工具调用摊下来可以忽略。但别把它放进大循环——每个环境打开都要新起一个 stdio 执行进程，这是插件 README 里的原话。

还有个隐形开销是 token。README 写了：`switch` 风格每个请求固定约 150 token 的 schema，每多注册一台环境再加约 8 个；选中远端时的运行时上下文约 60 token，选本机约 12。

## 换个问法：它到底帮我们多干了什么

前面那些坑是「能不能用」。真正该问的是它让哪些事从「办不到」变成「办得到」——换句话说，它省掉的是哪一段工作。

![换掉的那一件事](/images/dsh-env/fig5.png)

答案是一句：它把「把环境搬到 agent 脚下」换成了「让 agent 走到环境那里」。

![三层收益，从硬到软](/images/dsh-env/fig6.png)

下面这层拆开说。

### 第一层：同一套工具，换台机器执行

这是插件名字说的那件事，也是最直接的一层。

以前要让 agent 在构建机上干活，只有三条路：把仓库、SDK、依赖在那台机器上装一遍；开两个客户端各配一套；或者干脆不跨机。

现在不装客户端，不用两边配环境，直接把执行面切走，工具调用落到那边，本机的目录、PATH、工具链一件都不用备。

这条最有价值的形态是构建机：编译、跑测试、打镜像这些活本来就要一台主力机，agent 切过去之后，那台机器上不用再装一套客户端。

### 第二层：本机不必有那套工具链

这一层用户能立刻感觉到。

想查线上的 nginx 日志，本机不用装 `ssh` 之外任何东西；想跑一版只在 Linux 上编得来的二进制，本机不用装交叉编译器；想动 NAS 上的几百个小文件，本机不用先 SMB 挂载再挨个操作。

工具跑在目标机上，本机只负责发指令、看结果。这个方向上，本机退化成一块屏幕。

### 第三层：目录是一份，不是两份

这一层是我最看重的，也是官方那段话里没明说、但实际已经在做的。

传统做法是两边各有一份代码：本机改一份，传到远端再跑，跑完的结果再传回来，稍不留神就两边不一致。

选择主机时可以把目标目录指定过去，这次切过去直接对着**同一个目录**干活。`read` 读到的、`write` 改的、`bash` 跑的时候的工作目录，全是同一个，省掉的不是操作，是一整类「我改的是哪一份」的错。

在跨机场景里，这一条比前两条更值钱。因为跨机的成本从来不是传文件那几秒，是两份文件开始不一致的那个瞬间。

## 三次验证我看到了什么

不是功能清单，是我自己在三个场景里拿到的原始结果。

**场景一：切换之后，同一条命令落到另一侧。**

```
<input>  {"host":"lab","cwd":"/Users/hermes/wechat/labs/dsh-env"}
<result> Tool calls now run on "lab" (Lab box) in "...dsh-env"
```

之后所有 `read`、`write` 都跟着走。模型看不到「远端」这个词，它只是换了个目录在干活。

**场景二：围栏真的在拦。**

```
<input>  {"file_path":"/Users/hermes/wechat/labs/dsh-env/inside.txt"}
<result> Created file

<input>  {"file_path":"/Users/hermes/outside.txt"}
<result> Error: [sandbox: file access denied under workspace-write mode]
         code: FS_SANDBOX_DENIED
```

同一次会话里，目录里能写、目录外立刻拒。

但这条成立的唯一前提是 `cwd` 传对了。前面坑三写的那个事——不传就退回 home，围栏跟着放大到整个家目录——在这个场景里是致命的：你以为 agent 只能在工程里写，实际上它能在你 home 的任何地方写，而且不会报错。

**场景三：连接成本可以接受。**

`ssh localhost true` 三次是 0.09、0.10、0.11 秒。真跨机还要加网络延迟，一台同城机器大概再多 5 到 20 毫秒。

所以它不是「让每次调用快一点」的东西，是「让你不必在某台机器上装东西」的东西。省的时间在准备阶段，不在执行阶段。

## 一句话：它换掉的是「把环境搬过来」

以前的思路是把环境搬到 agent 脚下：装依赖、建镜像、复现工程。

这个插件反过来：让 agent 走到环境那里。

最受益的是那些「装环境比干活贵」的机器——装了一堆专用工具链的构建机、只有它能访问的内网主机、权限比笔记本大得多的瘦客户端。

对个人开发者，这一换的具体收益是：笔记本上不必再为每个项目备一套运行时。

## 边界

我用的「远端」是本机的 sshd，同一台机器、另一条登录通道。这足以验证通道是真的、围栏是真在拦，但验证不了跨机器的网络隔离、跨机延迟，也验证不了 Linux 上的 bwrap 路径。

全程 `--approval-policy never`，因为 headless 模式没有审批界面。有界面的 web 端行为可能不同，这一点没测到。

官方把它标成实验插件，Windows 明确没覆盖，接口随时会变。想试的人按我这套隔离开来，别在日用 profile 上装。

这篇测的是 2026 年 12 月 5 日发布的 alpha.4。下一版改了配置字段，本文的 overlay 就得重写。
