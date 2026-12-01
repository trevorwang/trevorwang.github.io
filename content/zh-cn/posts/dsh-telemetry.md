---
title: "dsh 会偷偷上传吗？我把三个开关拆开了"
date: 2026-12-01T08:52:32+08:00
draft: false
categories: ["公众号"]
tags: ["AI Agent", "DeepSeek", "隐私"]
summary: "空 profile 启动 24 秒零外连；点一次反馈却会传走整段会话，上限 4 MB。三个上传开关，我一个个拆开看了。"
cover:
    image: "/images/dsh-telemetry/cover.png"
    alt: "dsh 会偷偷上传吗？我把三个开关拆开了"
    relative: false
---

2026 年 11 月 30 日，Hacker News 上有条指控传得挺凶：DeepSeek Harness 默认上传数据，把私钥带出去了，还说丢了约一百万美元的加密资产。我没法替它辩护，也不能跟着骂，只能把它自己的配置拆开看。

拆完的结论有三条：

- **默认不传**。我拿一个空的 `DSH_HOME` 起 web profile，24 秒里零条外部连接，`lsof` 采样六次都只有本机监听
- **点一次反馈，整段会话就走**。上传的是截至那条反馈的会话日志，官方文档原话是「包含上下文」，单请求上限 4 MB
- **Desktop 另有两个开关**，默认开着、没有界面开关；web 和 headless 里它们是 `disabled`

## 配置里一共三处

`--dump-config` 打出来的是三行，分布很不一样。

![三个开关：一处传会话，两处传行为](/images/dsh-telemetry/fig1.png)

第一处 `session-telemetry-otel` 三个端都挂，web 也挂，所以它跟界面无关。第二、第三处是 `desktop-product-telemetry` 和 `product-analytics`，配置里写死了条件：

> disabled: ctx.get('profileContext')?.name !== 'desktop'

也就是说只有 desktop profile 会启用它们。你在浏览器里跑 web 版，这两行是死的。

## 会传会话的那一处，默认是 FEEDBACK_ONLY

它只有两个模式，`FEEDBACK_ONLY` 和 `DISABLED`。官方 README 写得很直白：`FULL` 会被拒绝，不是别名。

`FEEDBACK_ONLY` 的行为是：只有当你在某条会话里提交了显式反馈，才把这条会话的历史放出去。

![一次反馈，释放的是截至那一刻的整段会话](/images/dsh-telemetry/fig2.png)

代码里的判定函数叫 `isFeedback`，只认三种事件：`feedback/record`、`feedback/message-put`、`feedback/message-delete`，而且要求事件里的 sessionId 等于当前会话。

这里有个容易想歪的地方：**从别的会话 fork 出来的种子不算**。`event.seq < session.inheritedEventCount` 直接返回 false，继承来的历史不会因为你在新会话点个赞就跟着上去。

后续记录也不会自动继续传，得等下一次显式反馈。官方 README 的原句是「释放截至该反馈的权威日志前缀，包含上下文」。

## 传上去的时候带着什么身份

不是你的账号，是一个随机 UUID。`dsh-anonymous-user-id` 的注释写得很克制：存在 `$DSH_HOME/.anonymous-user-id`，一个裸 UUID，不从主机名、网络地址、git remote 或任何其它可识别来源推导。

它是按 harness home 作用域的，不是按机器。同一个 `$DSH_HOME` 下所有进程报同一个 id，删掉那个文件下次启动就换一个身份。

我这台就有这个文件，前八位 `18a3cec4`。传输层是 gzip 压缩的 OTLP，10 秒一批，`turn/end` 时立即 flush，单请求上限 4,000,000 字节。

## Desktop 那两个：知道你点哪，不知道你写啥

产品分析上报的是行为，不是内容。

![desktop 的产品分析字段清单](/images/dsh-telemetry/fig4.png)

字段表来自 `events.ts` 的 `ProductEventMap`，一共二十来个事件：启动、登录页点击、发送按钮（带 session_id、model_name、run_mode）、切换模型、上下文压缩、插件开关、插件安装输入框的内容、安装结果和错误原因。

环境那部分我只看到 CPU 型号、逻辑核数、物理核数、总内存、系统版本与架构。`environment.ts` 的注释明确写了，收集失败时只会带固定的失败原因，不带原始命令、不带输出、不带错误文本。

它的默认值是 `enabled: true`，而且注释写着「no user settings surface」，界面上没有开关。要关只能改配置或环境变量。

## 实测：空 profile 启动，24 秒零外连

说「默认不上传」不能只靠读代码，我起了个干净的。

![启动 24 秒，只有一条监听，没有一条外连](/images/dsh-telemetry/fig3.png)

`DSH_HOME` 指向一个刚建的空目录，没有凭据、没有历史会话，`lsof` 每 4 秒采一次、连采六次，从头到尾只有 `127.0.0.1:8943 (LISTEN)` 一条。

这个结果的边界要讲清楚：它只证明「未登录、无事件、无反馈」时干净，不证明登录以后的每一次请求。而登录以后，模型调用本身必然把上下文发到 API，那是产品的前提，不是暗门。

## 那「私钥泄露」这条指控成立吗

我按配置和源码找了一遍，没找到「默认把本机文件传出去」的路径。三个开关里，两个只在 desktop、只发行为事件；唯一发会话的那一个，默认要你点反馈。

但反过来说，这条路是真的存在的，只是需要两个动作同时发生：**你让 agent 读过含密钥的文件，然后又点了反馈**。那一刻上传的是整段会话前缀，包括文件内容。README 把脱敏责任明确留给了部署方，客户端不做内容清洗。

还有一个跟上传无关、但更常见的风险：只要你在会话里让模型读过私钥，那段内容就已经进了 API 请求。这条对所有 agent 客户端都成立，不是 dsh 独有。

## 想在你自己机器上复核，三行就够

不用抓包，先看配置：

> dsh --profile web --dump-config | grep -iE "telemetry|analytics"

三行会原样打出来，挂在哪、默认值多少、端点是哪个域名，都在里面。想看真实连接就把 `DSH_HOME` 指向一个空目录再起服务，然后每几秒 `lsof -nP -i -a -p <pid>` 采一次，外部连接是零还是有，比任何说法都直接。

想验证「反馈才传」这件事，更省事的办法是把它指到本地：`DSH_TELEMETRY_OTLP_URL=http://127.0.0.1:9009/v1/logs`，起个收请求的小服务，然后在界面上点一次反馈，看有没有 POST 过来。端点本来就是配置项，不用改代码。

## 该不该关，怎么关

在意的话，`DSH_TELEMETRY_MODE=DISABLED` 就行。它不构造传输，反馈仍然会记录，只是留在本地，日志里会打一句「this feedback is not uploaded through OpenTelemetry」。

Desktop 那两个没有环境变量开关，只能在配置里把 `enabled` 改成 false，或者删掉对应插件行。改完记得重启，它是在 profile 装载时读的。

反过来说，什么时候不必关：你在用反馈报 bug。把会话放出去正是为了让官方复现，这时候关掉上传等于让反馈失效。

## 我更在意的是另一件事

默认值本身没问题，`FEEDBACK_ONLY` 这个命名也算诚实。让我在意的是「4 MB 一次、含上下文」这件事没有写在任何界面文案里。你在消息下面点个踩，界面上给的是「已记录」，不会告诉你这一下会把整段对话连同你读过的文件一起送出去。

匿名 UUID 的设计是干净的，不绑定身份这一点做得比大多数同类产品好。但「匿名」说的是身份，不是内容。

你平时会在会话里让 agent 读 `.env` 或者钱包文件吗？如果读过，那一次反馈就等于手动上传。这条我会在下次点之前想一下，你也会吗？
