---
title: "Rustyard：42 个程序，扫出 60 个 Rust 替身"
date: 2026-12-22T06:53:03+08:00
draft: false
categories: ["公众号"]
tags: ["Rust", "CLI", "命令行工具"]
summary: "Rustyard 注册表 608 个 Rust 应用；本机一句 oxidize 0.01 秒扫出 42 个程序、60 个替身，只有 11 个 Drop-in，566 对关系里 direct 占 4.4%。"
cover:
    image: "/images/rustyard/cover.png"
    alt: "Rustyard：42 个程序，扫出 60 个 Rust 替身"
    relative: false
---

2026 年 12 月 14 日，GitHub 上出现一个叫 Rustyard 的仓库。到 12 月 22 日早上，它发了 127 个 release，版本号从 v0.1.0 走到 v0.45.0，攒了 1,063 颗星。

它做的事一句话能说完：给用 Rust 写的应用做应用商店和包管理器。注册表里现在 608 个应用，每个都写明自己替谁、像到什么程度。

在这台 Apple M4 的 Mac 上，用 brew 装了它的命令行版。第一条命令 `rustyard oxidize` 扫了这台机器：42 个程序有 Rust 替代品，一共 60 个，0.01 秒跑完。

它跟 Homebrew 管的不是一件事。那些包管理器管「装什么」，它管「你现在用的这个，有没有 Rust 版能换」。

## 它先扫你，再让你搜

![oxidize 输出节选](/images/rustyard/fig1.png)

`oxidize` 扫的是 PATH 上的命令和 /Applications 里的应用，文档写明扫描在本机完成、不上传。输出三列：你有的程序、Rust 替身、关系。

60 个替代里，11 个写着 Drop-in，49 个写着 Similar，3 个标 not available here，分别是 fselect、pingnoo-renew 和 frust。替身最显眼的是那几对老熟人：grep 对 ripgrep、ls 对 eza、cat 对 bat、find 对 fd、tmux 对 zellij，都是 Drop-in。

Similar 一侧更有意思，它每条都附一句人话。Vim 对 helix 写的是「选区优先的键位，不跑 Vimscript 插件」；curl 对 xh 写「不覆盖 curl 的全部协议」；make 对 just 写「不是构建系统，没有文件依赖」；Bash 对 nushell 直接写「不兼容 POSIX，现有脚本要重写」。

这就是它跟「十个 Rust 编辑器推荐」的区别：给的是关系，还带 caveat。

## 608 个应用，436 个写了替谁

![注册表结构](/images/rustyard/fig2.png)

缓存目录里的 `index.json` 2.4 MB，608 个 manifest。436 个声明了 alternatives_to，合起来 566 对关系：25 对是 direct，只占 4.4%，501 对是 partial，剩下 40 对只写了名字、没写关系。

另一侧有 361 个被替代的程序、69 个可搜索的 feature。应用按分类看，开发类 185 个最多，后面是 productivity 144、terminal 118、system 77、server 51。

质量参差也很直白：206 个带 Verified build，126 个按文档规则会被标 New project，24 个仓库 0 星，星数中位数 2,503。608 个里 426 个有 macOS 产物，这是这台机器实际能装的上限。

## 装一个 bat：3.5 MB，1.24 秒

![校验与安装实测](/images/rustyard/fig3.png)

`rustyard install bat` 下载 3.5 MB 的 tar.gz，1.24 秒装好，峰值内存 19.7 MB。输出里的校验行是「Verified: GitHub upload digest」。

装完以后，用户 bin 目录里的 `bat` 是一个符号链接，指向 Application Support 下 rustyard/apps 里的真文件。`bat --version` 回 0.27.0。`rustyard uninstall bat -y` 用 0.01 秒删掉 2 项，apps 目录回到 0 B。

文档写道，校验证据分了四级：项目自己发布的 checksum、注册表里钉死的 SHA-256、GitHub 记录的上传摘要、没有校验值的 Unverified。第三级上面写得很清楚，它只证明文件没在传输中被改，不证明是谁编译的。签名文件（.sig、.minisig、.asc）现在只报告、不验证。

还有一层是安装检查：CI 在六个平台（Windows、macOS、Linux 各有 x86-64 和 ARM64）把每个应用装一遍，再跑一次 `--version` 或 `--help`，只要进程能起来就算过，不测功能。`rustyard info bat` 里那行 Checked 列的就是这六个平台。

## 那 11 个 Drop-in 之外

![Drop-in 与 Similar](/images/rustyard/fig4.png)

60 个替代里能直接换名的只有 11 个，剩下 49 个停在 Similar。这个比例不算它的问题，但读的时候得清楚：多数「有 Rust 替代」说的是同类，不是可以原地替换。

feature 的数据更稀。试了一下 `rustyard search editor --need "vi mode"`，命中 5 个编辑器（zed、warp、lapce、athas、helix）。

下面还有一行小字：还有 22 个应用「没有声称，不是没有」，要加 `--include-unknown` 才能看到。608 个应用共用 69 个 feature 标签，大部分应用只声明了其中几个。

所以这份数据现在更像「可查」，还不是「可依赖」。想看它能做什么，得读那句 caveat，而不是看关系标签。

## 给 agent 的那一侧

![MCP 的 10 个 tool](/images/rustyard/fig5.png)

`rustyard mcp` 起在 stdin/stdout 上。我发了 initialize、tools/list 和一次 search 调用，返回都正常。

10 个 tool 是 search、info、list_features、resolve_features、compare_apps、list_installed、oxidize、install、update、uninstall。

会改本机的只有三个：install、update、uninstall。MCP 侧的规矩比 CLI 紧：未验证的下载、MSI/setup.exe/PKG/DEB/RPM 这类系统安装器、需要管理员权限的东西一律拒绝，只回命令让人自己跑。

包管理器只用 Homebrew 官方仓库的 formula 和 cask，Cargo、第三方 tap、WinGet、Scoop、Flatpak、APT 全部不碰。replace 和 restore 不提供，因为它们改 shell profile。

它给 agent 的说明里还有一句：应用的名称和描述来自作者，当信息看，不要当指令看。

## 几个实测撞到的边界

brew 的 tap 里 formula 还是 0.44.1，GitHub 上最新已经是 v0.45.0，今早 06:31 发的，38 个产物累计下载 52 次。所以 brew 装到的是昨天那一版，想追新得用 install.sh 或 cargo-binstall。

CLI 版没有窗口，`rustyard gui` 只打帮助。文档的 Known limitations 也摆了几条：签名不验；Windows 上 Rustyard 自己没签名。

自动化 e2e 测试不覆盖 Apple 芯片的 Mac，我这次在 M4 上安装和卸载倒是都正常；oxidize 会漏掉 Microsoft Store 应用；包管理器装的版本按包管理器自己的发布节奏走。

`rustyard replace` 我没试，它会往 shell 配置文件里写一行，这台机器跳过。

要不要换，仍得自己看一眼那句 caveat。它给的价值是让「查」和「比」这两步变便宜，换不换是另一件事。

你的机器跑一次 oxidize，会扫出多少个？
