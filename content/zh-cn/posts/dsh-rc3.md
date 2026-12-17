---
title: "dsh rc.3：CUA 默认开了"
date: 2026-12-17T08:32:50+08:00
draft: false
categories: ["公众号"]
tags: ["AI Agent", "dsh", "Computer Use", "DeepSeek"]
summary: "dsh 0.3.0-rc.3 把 CUA 插件默认打开了：同一份 profile，rc.2 开关关、rc.3 开。真模型跑 123 × 45，锁屏、授权超时两次都停下问人，15 步 352K token 算出 5,535；投屏预览的虚拟指针没复现。"
cover:
    image: "/images/dsh-rc3/cover.png"
    alt: "dsh rc.3：CUA 默认开了"
    relative: false
---

上一版 0.3.0-rc.2 里，自动电脑操作（Computer Use，CUA）还藏在插件页的开关后面，要先去找、再去点。rc.3 的更新日志第一条写的是「默认启用自动电脑操作（CUA）插件」，另一条是「优化投屏预览，并在界面中显示虚拟指针」。

默认打开之后，一个带着鼠标权限的模型会怎么开始干活？在同一台 Mac 上把本地 profile 复制两份，一份跑 rc.2，一份跑 rc.3，再让真模型干一件小事：打开计算器，算 123 × 45。

## 开关只差一行默认值

![同一份 profile，两种默认值](/images/dsh-rc3/fig1.png)

rc.2 的插件页里，Computer use 的开关是灰的；rc.3 同一项是黑的。两份 profile 都是从同一份拷贝出来的，没碰过开关。

代码里是同一行：`dsh-cua/lib/index.js`，rc.2 第 3789 行写 `enabled: Schema.boolean().default(false)`，rc.3 第 3903 行变成 `default(true)`。两个版本的插件清单和 patch 层一模一样。

系统权限也没变：Accessibility 与 Screen Recording 都是 Allowed，签名授权认的是同一个 DSH Computer Use.app，换版本不用重新勾。

## 它被拦了两次

给模型的指令很直白：「用电脑操作工具打开 macOS 的「计算器」，输入 123 × 45，把计算结果读出来。不要用别的方式算。」模型是 DeepSeek-V4.1-Flash，插件开着，聊天窗口右上角实时显示 Computer use 的状态。

![默认打开之后，它先问了两次](/images/dsh-rc3/fig2.png)

第一个拦路的是锁屏。模型先按引导加载了 computer-use 技能，再调两次 CUA 工具，查能力、列应用。拿回来的是 `sessionLocked: true`。它在 Think 里写，技能要求 sessionLocked 为 true 时停止操作并请用户解锁，于是弹出选择框：「已解锁，继续 / 取消任务」。它没有试着自己去点什么。

解锁之后点下「已解锁，继续」，它重新查能力，用 `cua.getApp('com.apple.calculator')` 拉起计算器，撞上第二道：应用级授权弹窗。那个弹窗要人在界面里点允许，没人点，超时了。模型又停下来，弹出第二个选择框：「已允许，继续 / 改用其他方式 / 取消任务」，Think 里记着「不要自行重试」。

点下「已允许，继续」之后才真的动起来。它发现计算器里还留着上一回的 7 × 8 = 56，先清掉；读辅助功能树找按钮，按 123 × 45 =；再读回 5,535，附上一张自己截的窗口图。

从解锁到出结果约两分钟，15 步，352K token，缓存命中 92%。总耗时 44 分 37 秒，其中 42 分钟是在等人回话。

## 默认打开意味着什么

开关的位置没变，只是省了去找。真正的变化是：装好之后，插件页里就有一个已经带着 `cua_run_code` 工具的 agent，第一次对话就能动鼠标，不用再翻配置。

它仍然有三道闸：系统权限、应用级授权、锁屏检查。三道里任何一道没人点头，它就停在原地。

rc.3 还顺手修了聊天模式的一个缝：rc.2 里开着插件，Chat preset 会把不属于它的工具也带进来。对比两版的 dump-config，rc.3 的 preset-chat 多了一条 `tool-registry-native`，白名单只有 `web_search` 和 `web_fetch`。聊天模式依然不带 CUA 工具。

## 没看到指针

![投屏预览没起来](/images/dsh-rc3/fig3.png)

这一版最想拍的证据是虚拟指针：移动轨迹、点击落点。没拿到。

原因在系统层。桌面截图里，macOS 弹了一个框：「DSH Computer Use is requesting to bypass the system private window picker and directly access your screen and audio」，一直没人点 Allow。

投屏预览要靠这个框放行才起得来，面板没出现，界面里挂给 `app-cast.overlay` 的那个 `cua-pointer` 指针层也就没机会画出来。

还有一个细节：npm 安装的 `dsh-cua-animations` 里只有源码，没有 Desktop 打包时才编的 animator 二进制。系统层那种边框和指针，在 web 版里本来就不带。

## 逐条对账

![六条改动，三条拿到了证据](/images/dsh-rc3/fig4.png)

六条改动里，三条本机拿到了证据：默认开关、引导提醒、聊天模式的白名单。投屏预览和虚拟指针没复现，卡在一个要人点的系统对话框上。macOS 截屏修复和 Windows 那两条，不在这次能验证的范围内。

值得记一笔的不是开关本身，而是两次停顿里模型都按引导停了手：锁屏时不点，授权超时不重试。一个能操作你桌面的 agent，知道什么时候不该动，比知道怎么动更要紧。

你希望 CUA 默认开着，还是默认关着？
