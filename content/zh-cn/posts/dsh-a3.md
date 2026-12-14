---
title: "dsh 新加的三个插件，两个要账号，一个 web 里没有"
date: 2026-11-29T09:07:44+08:00
draft: false
categories: ["公众号"]
tags: ["DeepSeek", "dsh", "插件"]
summary: "dsh 0.2.3-alpha.3 加了语音输入、语音朗读、Office 预览三个插件，本机只有语音输入能立刻用起来，代价是 1 GB 磁盘和十分钟准备，npmmirror 上那个包还是 404。"
cover:
    image: "/images/dsh-a3/cover.png"
    alt: "dsh 新加的三个插件，两个要账号，一个 web 里没有"
    relative: false
---

dsh 0.2.3-alpha.3 加了语音输入、语音朗读、Office 预览三个插件。我在本机升级、装上、把插件页翻了一遍。三个插件里，只有语音输入能在这台机器上立刻用起来，代价是 1 GB 磁盘和十分钟准备：

- **npmmirror 装不上这个版本**，`@deepseek-ai/dsh-tool-document` 在镜像站是 404，得换官方源
- **两个插件要 DeepSeek 账号**，没登录的时候朗读按钮根本不出现，语音输入只能退到本地模型
- **Office 预览装了也没用**，bundle 开在 profile 里、配置两行都在，web 客户端的插件列表里搜不到

发布说明写了四个新插件，第四个是 IM 即时通讯。但 0.2.3-alpha.3 的 npm 包里只装了三个可选 bundle，我没找到 IM 那个包。

## 先说装的过程，镜像这关就卡了

据 GitHub 发布页的记录，0.2.3-alpha.3 是 2026 年 11 月 28 日 12:36 UTC 发出来的，官方提到这次一共加了四个插件。我在本机跑 `npm i -g @deepseek-ai/dsh@0.2.3-alpha.3`，第一次直接失败，报的是：

> 404 https://registry.npmmirror.com/@deepseek-ai/dsh-tool-document/-/dsh-tool-document-0.2.3-alpha.3.tgz

加上 `--registry=https://registry.npmjs.org` 才装上，本机从 `0.2.2-rc.5` 变成 `0.2.3-alpha.3`。

顺手记一句：alpha.2 的发布说明只有一条，Node 版本要求抬到 24.22.3 或 26.13.1，官方把那一次单独发了一版。我这台是 26.13.1，正好压线。

![这台机器上升级后的六个数字](/images/dsh-a3/fig4.png)

三个插件不是默认开的。它们属于 `OPTIONAL_BUNDLES`，要自己加进 profile：

> dsh plugin --profile web add @deepseek-ai/dsh-read-aloud-bundle@0.2.3-alpha.3
> @deepseek-ai/dsh-experimental-voice-input-bundle@0.2.3-alpha.3
> @deepseek-ai/dsh-office-frame-forwarding-bundle@0.2.3-alpha.3

pnpm 走 profile 自己的目录，下 24 个包用了 2.4 秒，装完自动写进 `dsh.profile.bundles`。这一步没什么坑，坑在后面。

## 插件页上看得见什么

重启 web profile，插件页的实验性分区一共六项：

![实验性插件列表，语音输入和朗读已开](/images/dsh-a3/fig1-plugins.png)

这六项分别是语音输入、朗读、自定义插件索引、自动授权评审、变更请求与工作树，以及连接器。前两个的开关是开的，因为我把对应的 bundle 加进了 profile，后四个随包自带、默认关闭。

Office 预览不在这个列表里。但它的配置确实加载了：

`--dump-config` 里剩下两行：一行 id 是 `frame-forwarding`，指向 `@deepseek-ai/dsh-frame-forwarding`；另一行 id 是 `office-preview`，指向 `@deepseek-ai/dsh-client-ui-office-frame-forwarding`。

`--dump-config` 里这两行都在，说明 Host 侧已经起来了。包自带的 README 写道：这个插件的原生帧由 Desktop 持有，**只在 Desktop 里渲染**，web 上沿用原来的 PDF 和表格预览。

我这台的 Desktop 还是 0.2.1-rc.2，所以我没测到原生预览。这条只能算「装了、开了、web 里没有」，不能说它坏了。

## 语音输入：云端要账号，本地要 1 GB

详情页把两条路摆得很清楚。

![语音输入：云端要登录，本地模型 1 GB 起](/images/dsh-a3/fig2-voice.png)

识别器默认是 `auto`，`--dump-config` 打出来的组合顺序是：

`defaultProvider` 是 `auto`，`autoOrder` 依次是 `deepseek-asr` 和 `sensevoice-local`。

登着 DeepSeek 账号或配了 API Key，走云端识别，不用下载模型。反之退到本机 SenseVoiceSmall，INT8 量化版，官方给的口径是磁盘约 1 GB、内存约 1 GB、首次准备 10 分钟，视网络而定。

详情页还有一行容易被忽略：音频在运行 DSH 的那台机器上识别，如果模型要下载，那台机器得能连上你选的下载源，必要时自己配代理。我这次就是把代理挂在 shell 上才通的。

这条的边界在「本地不等于免费」：1 GB 磁盘、1 GB 内存，换回来的是不联网也能听写。云端那条的代价是隐私，录音会发到 DeepSeek 服务。

## 朗读：没登录，按钮根本不出现

朗读插件的详情页第一行就是这句：

> Sign in to DeepSeek or configure an API key to show the Read aloud button under replies

所以没凭据的时候你看不到喇叭，也测不了。这一点比语音输入更硬，语音输入至少还有本地兜底。

![朗读：Stella 音色、按字符计费、支持十种语言](/images/dsh-a3/fig3-readaloud.png)

有凭据之后能调的只有三样：音色（Stella 女声、Tide 男声）、段长、低水位。

段长的默认值我从 `dsh-read-aloud` 的源码里读出来，写在一个 zod schema 上：`segmentSeconds` 默认 30 秒（范围 5–300），`dispatchBelowSeconds` 默认 15 秒。也就是说一段 30 秒，播到剩 15 秒时去要下一段。

计费按提交的字符算，汉字算 2 个单位，一次请求上限 10,000 个单位，折算下来一次最多 5,000 汉字。官方 11 月 23 日那篇设计说明写道：朗读按播放进度逐段提交，提前停止只为已经请求的段付费，最多多付一段加 15 秒。

支持的语种列了十种：普通话、粤语、英语、日语、韩语、马来语、阿拉伯语、印尼语、泰语、越南语，语种从文本里自动判断，界面上不给你选。

## Office 这个插件，三种能力分在三个地方

这里要拆开说，不然容易以为是同一个东西。据官方 10 月 31 日那篇设计说明，Office 侧一共有三种能力，团队提到它们分别属于三个不同的部署层：

原生预览只活在 Desktop，web 上给的是 PDF 和表格的回退渲染，我在上面已经说过。

第三种是给 agent 用的三个工具：`document_render`、`document_convert`、`document_recalculate`。标准模式和 PTC 模式的预设都会挂载它们，也就是说 web 端也能用这套工具。

转换的格式矩阵是写死的：Word 出 `pdf`、`docx`、`odt`、`txt`，Excel 出 `pdf`、`xlsx`、`ods`、`csv`，PowerPoint 出 `pdf`、`pptx`、`odp`。往 CSV 转的时候如果工作簿有多个 sheet，必须指定 `sheet`，否则调用直接报错。

这三个工具不在每次请求里常驻。加载 `office` 技能之后才会被挂上，官方给的口径是三个工具的声明合计约 1,988 个字符，没加载技能的会话一分钱都不花。

代价也写清楚了：转换出的文件放在 `$DSH_HOME/office-kit/outputs` 下，按调用方会话分组，过了保留期就删，所以官方提示拿到路径后要立刻用 shell 复制走。远程工作区（比如 SSH）连转换都不允许，因为远程 shell 读不到 Host 的输出目录。

## 什么时候别升

只跑 headless 或 SDK 的，这次升级对你没意义，三个插件都是客户端功能，语音和 Office 都挂在 UI 上。

用 Linux 的再等等。语音输入那篇设计说明明确写了 Windows、Linux 真实机器和签名后的安装包还没验收，本地推理只在 Node 24 和 Electron 44 上验过。我这台是 macOS，也只能代表 macOS。

想用 Office 原生预览的，得先有 Desktop 端的新版本。web 端只有 PDF 和表格的回退，改不了这条路。

真正值得现在动手的是另一种：你天天在 dsh 里敲长 prompt、写会议纪要、让它读文档。语音输入和朗读这两个插件，就是给这种用法准备的。

## 那就直说了

三个插件里，语音输入是唯一一个「装上就能用、不用账号」的，代价是那 1 GB。朗读做得干净，但它把「要不要用」这个决定交给了账号状态。Office 预览则是另一种情况：能力做在 Desktop 里，web 端连入口都不给，用户会以为插件没装上。

我比较在意的是发布说明和实际包对不上。说明里四个插件，包里三个 bundle，IM 那个既不在 `OPTIONAL_BUNDLES` 也不在依赖里。这不是 bug，但它会让照着说明去装的人白找一圈。

你手上的 dsh 是哪个版本？如果你也开了语音输入，第一次准备花了多久、模型占了多少磁盘？我这台还没点那个下载按钮，因为 1 GB 进来容易，清出去麻烦。
