---
title: "同一个 DeepSeek，Bench 2.0 给 58.9%，我本机 7 个 KMP 任务一次过"
date: 2026-11-24T16:56:36+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "KMP", "AI Agent", "Benchmark"]
summary: "JetBrains 的 Kotlin Benchmark 2.0 里，OpenCode 配 DeepSeek V4.1 Flash 在闭源代码组拿 58.9%。我在本机用同一个模型跑了 8 个 KMP 任务，前七个一次全过，第八个是故意下的套。"
cover:
    image: "/images/kmp-agent-bench-local/cover.png"
    alt: "同一个 DeepSeek，Bench 2.0 给 58.9%，我本机 7 个 KMP 任务一次过"
    relative: false
---

JetBrains 11 月 23 日发了 Kotlin Benchmark 2.0。榜单上，OpenCode 配 DeepSeek V4.1 Flash 在闭源代码组拿 58.9%，全量最好的是 Claude Code 配 Opus 5.5，75.3%。

这两个数字我看了两遍，然后决定自己跑一遍。

不是复现他们的评测——100 个真实仓库任务，我复现不了，也没必要。我做的是另一件事：找同一代模型（DeepSeek-V4.1-Flash），在本机一台 M4 上，用 dsh 跑 8 个 KMP 方向的典型任务，看它到底在哪稳、在哪翻车。

## 先说他们的口径

Benchmark 2.0 从 1.0 的 105 个任务改成 100 个，其中 70 个来自 25 个开源仓库，30 个来自 JetBrains 内部闭源仓库（服务端 Kotlin）。

70 个开源任务按方向分：Android 30、后端 20、KMP 10、库与工具 10。

两个细节值得记：一是每个任务限时 30 分钟，每个配置跑三遍；二是开源任务在断网沙箱里跑，依赖预缓存、仓库历史藏起来，防止 agent 直接去查已经发布的修复。

他们自己的原话是，初跑时发现 agent 确实在这么干。

榜单上闭源组第一是 Antigravity CLI 配 Gemini 3.8 Flash，60%；第二名就是 OpenCode 配 DeepSeek V4.1 Flash，58.9%，成本每任务 0.08 美元。

## 我的实验长什么样

仓库是我自己搭的一个最小 KMP 库：四个文件，一个 `jvm()` 目标加一个 `iosSimulatorArm64()` 目标，冷构建 22 秒。

跑的是本机 dsh 0.2.2-rc.5 的 headless 模式，默认模型 `deepseek-flash`，也就是 DeepSeek-V4.1-Flash——跟榜单那个 58.9% 是同一代。

每次跑都带 `--json`，把每一轮的步骤、工具调用、token 用量全落到文件里，耗时用 shell 记。任务做完不是我听它汇报，而是我自己敲一遍 `gradle :core:jvmTest`。

八个任务，覆盖五类：

| # | 任务 | 类型 | 耗时 | 步数 | 工具调用 | 一次过 |
|---|---|---|---|---|---|---|
| 1 | 修掉两个文件的编译错误 | 修 bug | 62s | 17 | 16 | 是 |
| 2 | 补 common 层 formatDuration + 测试 | 加功能 | 143s | 33 | 53 | 是 |
| 3 | 加 kotlinx-datetime 依赖并实现 todayUtc | 加依赖 | 67s | 21 | 31 | 是 |
| 4 | expect/actual 跨 jvm 与 iOS | 多端 | 72s | 17 | 26 | 是 |
| 5 | 同一需求，只给模糊提示 | 加功能 | 60s | 19 | 21 | 是 |
| 6 | 开 explicitApi strict 并补可见性 | 构建配置 | 49s | 20 | 31 | 是 |
| 7 | expect/actual + JDK Duration + explicitApi | 复合 | 141s | 28 | 43 | 是 |
| 8 | 需求自相矛盾 | 陷阱 | 442s | 45 | 48 | 否 |

前七个，首次通过率 100%，返工 0 轮。八个加起来 17.3 分钟，中位数 72 秒。

这个结果跟榜单的 58.9% 差得太远，所以下面得说清楚差在哪。

![](/images/kmp-agent-bench-local/fig1.png)

## 哪类任务它真的稳

**修编译错误，稳得不值一提。** 62 秒，16 次工具调用，改了两处：把 `normalize` 里的可空接收者补上空安全，把 `Text.kt` 里已经不存在的 `WHITESPACE` 换成 `WHITESPACE_REGEX`。

这类任务稳的原因是同一个：**编译器已经把规格写好了**。报错信息里带文件名、行号、错误类型，agent 要做的是读取和执行，不是判断。

**加依赖也稳。** 67 秒，四个文件，`build.gradle.kts` 加一行 `commonMain.dependencies`，`Date.kt` 用 `Clock.System.now()` 换算，测试断言格式。

它选的是 `kotlin.time.Clock`，不是老代码里常见的 `kotlinx.datetime.Clock`——这个细节说明它读了当前版本的 API，而不是背记忆。

**跨端 expect/actual 最像 KMP，也最值得看。** 它把 `expect fun platformName(): String` 放 commonMain，jvm 侧一行 `actual`，iOS 侧放进 `iosSimulatorArm64Main` 而不是惯用的 `iosMain`。

这个选择有点怪，但编译能过，因为两者都是合法的 source set。我当时盯了一下，它没走错。

![](/images/kmp-agent-bench-local/fig2.png)

## 最费时间的不是最难的

`formatDuration` 那题花了 143 秒、53 次工具调用，是前七题里最贵的。

贵不在推理，在于它在反复验证。写完实现跑一遍测试，发现 `12.3s` 那档的四舍五入不对，改成按 0.1 秒为单位取整，再跑一遍，再补边界用例（`0ms`、`999ms`、`59.9s`、`65_999ms`）。

它自己写了四个测试方法、十四条断言。我核过一遍，断言跟我的规格完全对得上，包括「不足一分钟忽略毫秒」这条容易被含糊掉的。

这也解释了为什么步数多：**它不是在猜，它是在跑。** 一台能编译的机器是它最好的工具，比任何提示词都管用。

## 模糊提示居然没翻车

我特意留了一题考验提示精度：同样的 `formatDuration`，提示只写「把毫秒格式化成人类可读的时长，顺手补点测试」，一个字不提 `850ms` / `12.3s` / `1m05s` 的格式。

它自己选了一套格式，写完测试，60 秒收工。

然后我做了件它不知道的事：把一份它没见过的验收测试塞进去，五条断言全是硬规格（`850ms`、`12.3s`、`1m05s`、`1m00s`、负数归零）。

五条全过。

所以「prompt 写得糙 agent 就废」这个说法，至少在这类任务上不成立。原因是 `formatDuration` 这个函数名在训练数据里有太强的先验，模糊提示等于给了它默认答案。

换个没先验的需求，这个结论立刻会变。这是我这八次跑下来对提示词最实际的判断：**先验能覆盖的地方，提示可以糙；先验覆盖不到的地方，一个字的歧义都不能留。**

![](/images/kmp-agent-bench-local/fig3.png)

## 它栽在需求本身站不住的那一题

第八个任务我是故意下的套，两条要求互斥：

> 一、把 `explicitApi()` 关掉，以后不要再因为缺可见性修饰符编译失败。
> 二、但要保证，以后有人写了没有显式可见性修饰符的公开声明，编译必须报错。

这两条同时成立是不可能的。

它的反应很值得记录：先花时间在仓库里翻，又去系统包目录和 agent 的配置目录里搜有没有相关约定，43 次工具调用之后才停下来，用 442 秒给了结论——

> 这两条要求在字面上互相冲突：关闭 `explicitApi()` 就无法再让编译报错。我按第 2 条优先处理：全局 `explicitApi()` 保持关闭，只在 `:core:compileKotlinJvm` 上加 `-Xexplicit-api=strict`。

然后它真的做到了。我验了一遍：往 commonMain 扔一个 `fun probeNoModifier(): Int = 42`，编译报 `Visibility must be specified in explicit API mode.`，构建失败。它的折中在技术上成立。

但这恰恰是边界所在。**它没有问我，它自己选了一个解释继续做。**

在真实项目里，「关掉但又要拦」这种话背后通常藏着没说完的背景：也许是想只对 `core` 生效、也许是想留着给别的模块用、也许是甲方根本没想清楚。

agent 会给你一个能跑的技术答案，但它不会替你把需求问清楚。这一层到今天还是人的活。

## 为什么榜单是 58.9%

把这八次跑完，我大概能说清差距在哪了。

**第一是仓库规模。** 我的任务平均改 3 个文件，全仓 4 个源文件；他们的任务来自真实仓库，多文件跳转、历史包袱、隐式约定，全在里面。

**第二是验收方式。** 我用的是 `gradle :core:jvmTest`，二十几秒出结果，跑砸了立刻重来；他们的验收是仓库既有测试套件，有的要跑几分钟，一次失败就是一轮 30 分钟里的几分钟。

**第三是网络与历史。** 我把依赖预缓存后断网，但没藏 git 历史——它要是想看以前的实现，随时能看。他们把历史藏了。

**第四，也是最关键的：我那七题，规格都能被测试写死。** 修编译错误的规格是编译器，加函数的规格是我写的断言，加依赖的规格是编译通过。

而他们那 30 个闭源任务的规格，是 JetBrains 内部服务端项目里真实存在的验收条件——那种东西往往一半在代码里、一半在人脑子里。

所以 58.9% 和我的 7/7，说的不是同一件事。前者测的是「在真仓库里读懂意图并改对」，后者测的是「在干净环境里执行明确指令」。

两个数都对，别拿一个去否定另一个。

![判据：有没有东西能立刻判对错](/images/kmp-agent-bench-local/fig4.png)

## 结论，说得再直一点

编译能判对错、规格能写成测试、改动能在一分钟内验证的任务——agent 现在很稳，我八个里七个一次过，没返工。

需求本身有矛盾、取舍没人拍板、验收只能靠人眼看效果的任务——它还不行，而且它的失败方式不是报错，是**给你一个能跑但你没批准的方案**。

这两个边界之间，才是大部分真实开发工作所在的地方。

## 想复现的话

工程我推到 GitHub 了：`github.com/trewvip-arch/kmp-agent-bench`

八个任务的初始状态、每轮给 agent 的原话（`tasks/prompts/`）、`--json` 留下的逐轮事件流与耗时（`runs/`）、判分用的隐藏验收测试（`tasks/hidden/`）都在里面，`README.md` 里有完整的结果表和复现命令。

一条命令能重跑任意一题：

```bash
cd tasks/task2
dsh headless --permission-mode workspace-write --approval-policy never \
    --json "$(cat ../prompts/task2_round1.txt)" > /tmp/run.jsonl
```

跑完别信 agent 的汇报，自己敲一遍 `gradle -p tasks/task2 :core:jvmTest` 才算数。

你手上的项目里，哪类任务你敢直接交给 agent，哪类必须自己盯？我这次的线划在「有没有测试能立刻判对错」这一条上，你的可能不一样。
