---
title: "酷狗开源的鸿蒙迁移工作台，能替你迁过去吗？"
date: 2026-12-08T08:18:19+08:00
draft: false
categories: ["公众号"]
tags: ["鸿蒙", "HarmonyOS"]
summary: "酷狗开源的鸿蒙迁移工作台，官方口径人力省约 80%、还原度约 95%。两个仓库一个 9 star、一个 1 star；壳是 Next.js 的六万行，里子是 51 个文件的 Python CLI、40 个子命令。"
cover:
    image: "/images/harmony-wb/cover.png"
    alt: "酷狗开源的鸿蒙迁移工作台，能替你迁过去吗？"
    relative: false
---

12 月 7 日，IT之家 报道酷狗开源了鸿蒙转译研发工作台，给出两个数字：**人力投入节省约 80%，单需求还原度约 95%**。

两个仓库，同一天建仓，同一天停更。star 一个 9，一个 1。

我把两部分都在本机跑起来了：Python 那套一路跑到出回执，Web 那套页面也开起来了。这篇写的不是「它发布了什么」，是**它到底替你干了哪一段活**。

## 先分清：开源的是两样东西

![两个仓库，一次体检](/images/harmony-wb/fig1.png)

`harmony-ai-workbench` 是壳：Next.js 15 + React 19 + Ant Design 5，483 个 ts/tsx 文件、六万行，页面是登录、AI 员工、知识库、转译台、集成台。

`android-to-harmony-harness` 是里子：Python 3.9–3.12，51 个文件、一万一千行，一个 CLI，40 个子命令。

工作台自己的 README 写得很清楚：**转译台的源码编码、构建和设备验收能力由 harness 提供**。

也就是说，真正干活的不是那个好看的界面，是另一个仓库里那套命令行编排。

![Web 那套跑起来的样子](/images/harmony-wb/shot-login.png)

## Python 那套：本机三连，全过

第一关就不是 Python 版本。本机默认是 3.15，它的依赖锁只认 3.9–3.12，直接拒绝启动：「select that interpreter」。我用 uv 装了一个 3.12，建了独立 venv 才进去。

进去之后三步都顺：

![bootstrap、capabilities、selftest](/images/harmony-wb/fig2.png)

`bootstrap` 回 `dependencies_ready`；`capabilities` 吐出契约 `migration-harness/1` 和 40 个子命令；`selftest` 11 项全过。

真正值得看的是 capabilities 里那两行：视觉比对阈值 `SSIM ≥ 0.85`、`MAE ≤ 0.12`，以及 `huawei_provider: not_configured`。

前者说明它把「像不像」变成了可计算的数，后者说明华为侧的能力它没带。

## 自检全绿，但它不肯给你签发

selftest 的输出里有一行，我看了两遍：

```
"scope": "offline synthetic portability;
          no real DevEco build, browser, device, business acceptance"
"quality_gate_granted": false
```

翻译过来：这次自检只证明了「这套东西在离线合成环境里能跑」，**没有任何一次真实的 DevEco 构建、没有浏览器、没有设备、没有业务验收**，所以不给签发质量门。

这不是免责声明写得漂亮，是它的设计。后面我跑离线 demo 时，同一个态度又出现一次。

## 我把 demo 跑到底了，结论是 demo_only

![demo 的结论卡](/images/harmony-wb/fig3.png)

五个验收点全过、零失败、执行 0.58 秒——回执状态写的是 `demo_only`。

同一份回执里还自带三条限制，第一条就够狠：

- 覆盖率只对「已声明的状态清单」有效，语义是否完整需要人来看
- 本地批准记录需要可信的人来签，**这个 CLI 没法认证一个真人**
- 分数仅供参考，内置像素比对默认不开，也不带华为侧 provider 或设备认证

所以它把「通过」和「可交付」拆成了两个东西。官方文档里的门槛写得更死：全量交付要求 `verify=delivery_ready`、开发交接是当前的、且没有待办的 Agent 任务；演示、自检、局部通过、Agent 自报完成，都不授予真实交付。

这一条我认为是整套工具里最值钱的设计。

## Web 那套也起来了，但往后三道闸全卡住

![Web 启动链与三道闸](/images/harmony-wb/fig4.png)

`npm install` 451 个包 17 秒，`db:push` 28 毫秒建好 SQLite，dev server 2.6 秒 ready，`/login` 返回 200、197 KB。界面是真的能开。

再往后就都是墙：

**OpenCode 版本。** README 固定校验 `opencode-ai@1.18.3`，我本机装的是 `1.2.27`。AI 员工和集成台依赖它，版本对不上就起不来完整栈。

**DevEco 与 SDK。** 真实转译要在鸿蒙工程里编译，本机没有。

**真机。** 设备截图那条命令直接报 `hdc must be an absolute executable file`——因为根本没装 hdc，鸿蒙的调试桥。

三道闸都不是 bug，是前提：这套工具假设你已经在鸿蒙那边有了完整环境，它负责的是「怎么管这次迁移」。

## 那 80% 和 95% 是什么

是公司口径，我复现不了，两个仓库里也没有配套的方法学：没有样本量、没有基准项目、没有度量脚本。

仓库里能量化的只有两样东西：

1. **视觉口径**：SSIM ≥ 0.85、MAE ≤ 0.12，全图和所有必验 ROI 都要满足（这条在 `VISUAL.md` 里）
2. **流程口径**：本地批准要人签、设备结论如实记录失败和未完成、代码与知识合入仍由人决定

一个是「像不像」的阈值，一个是「谁来签字」的规矩。没有一个是「转得多快」。

## 它开源的是一套验收机器

所以回到标题那个问题：能替你迁过去吗？

**不能替你把代码转过去，但能替你把「这次迁移算不算完成」管住。**

转译本身还是 agent 加 DevEco 干的活，这套东西管的是另一件事：谁在什么时候、拿什么证据、按什么阈值、判定这一步过了；没过的东西保留着，不许被下一次成功覆盖掉。

对已经在做鸿蒙迁移的团队，这个比转译器有用——因为迁移真正的成本不在写代码，在「改完了，但没人说得清改得对不对」。

对只想找「一键 Android 转鸿蒙」的人，这里没有。两个仓库加起来九万行，没有一行是转译规则。

## 两个可以立刻抄走的设计

不管你做不做鸿蒙，这两条都能用：

**自检报告必须自带 scope 和不授权声明。** 它写的是「offline synthetic, no real build/device/acceptance」加 `quality_gate_granted: false`。你的 CI 绿灯有没有这句？没有的话，绿灯就只是「机器跑完了」。

**状态分级，演示永不升级为交付。** `demo_only` 和 `delivery_ready` 是两个状态，前者跑得再漂亮也不会自动变成后者。这条把「Agent 说自己做完了」这个最危险的信号，隔离在交付之外。

## 边界

我只验到编排层和 Web 壳：没有 DevEco、没有鸿蒙真机、没跑过一次真实业务迁移，所以 80% 和 95% 我一个都没复现。

两个仓库都是 2026-11-18 建仓、当天停更，star 9 和 1，没有许可证文件。当成「一次性开源投放」看更合适：能读到他们怎么想，但别指望社区在维护。
