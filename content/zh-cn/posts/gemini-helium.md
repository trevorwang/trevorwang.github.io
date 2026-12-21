---
title: "Gemini Helium：同样的价，默认档位先降一格"
date: 2026-12-21T08:30:00+08:00
draft: false
categories: ["公众号"]
tags: ["Gemini", "Google", "AI 模型"]
summary: "Gemini Helium 与 Hydrogen 同价，官方说的少 40% 输出 token，比的是默认 HIGH 对 Hydrogen 最高档 XHIGH；Artificial Analysis 上两档都是 50 分，同档 xhigh 反而贵 5%。"
cover:
    image: "/images/gemini-helium/cover.png"
    alt: "Gemini Helium：同样的价，默认档位先降一格"
    relative: false
---

11 月 12 日 Google 发 Gemini 4 Hydrogen，12 月 18 日发 Gemini Helium。隔了 36 天，名字的变化比模型更显眼：编号没了，改叫 Helium，文档里五个核心模型凑成一串元素名，Helium、Neon、Hydrogen、Carbon、Argon。

发布稿里最响的一句不是「更强」，是「默认思考档位就追平 Hydrogen 的最高分，输出 token 还少 40% 多」。

少 40% 的输出 token，听起来像模型瘦身成功。把发布博客、Google Cloud 的模型页和 Artificial Analysis 的对比表放在一起对，这笔账的省法跟直觉不太一样。

![Helium 和 Hydrogen 同价](/images/gemini-helium/fig1.png)

## 先看价目表：一格都没动

Helium 的标准价是输入 $1.50 / 百万 token、输出 $7.50 / 百万 token，缓存读 $0.075，缓存写 $1.875。一个月前 Hydrogen 上线时也是这三个数。

再往上，Neon 是 $3.00 / $15.00，Carbon 从 12 月 1 日起是 $4.00 / $20.00。Helium 待的是那个便宜档位，没有涨价，也没有降价。

有区别的是区域价格，Global 端点 $1.50，non-global 端点 $1.65，贵一成。

价格没变，token 少四成，成本自然少四成，如果真是同一个档位比的话。

## 那 40% 是跟哪一档比的

官方原话是这样：

> At its default thinking setting, it matches Hydrogen's top intelligence score while using over 40% fewer output tokens.

关键词是 default 和 top。Google Cloud 的文档把档位写清楚了：Helium 有 MINIMAL、LOW、MEDIUM、HIGH、XHIGH 五档，默认 HIGH；Hydrogen 只有四档，默认也是 HIGH，没有 MINIMAL。

这句话翻成直白的话是：Helium 默认的 HIGH，追平的是 Hydrogen 最高的 XHIGH，然后 token 省 40%。跨了一档比。

![Artificial Analysis 对比页](/images/gemini-helium/fig2.png)

Artificial Analysis 的 v5.1 榜给了逐档数字。Helium 的 HIGH 是 50 分，Hydrogen 的 XHIGH 也是 50 分，官方那句话在第三方榜上对得上。同档位比，Helium 的 XHIGH 55 分对 Hydrogen 的 XHIGH 50 分，HIGH 50 对 47，MEDIUM 40 对 36。

再看同一张表的 cost per task（每个任务花多少钱），结果就反过来了：XHIGH 那行，Helium $3.80，Hydrogen $3.61，Helium 反而贵 5%。HIGH 档 $2.28 对 $2.17，MEDIUM 档 $0.91 对 $0.90。

省钱的方式不在「同一档更便宜」，在「可以停在更低的档」：LOW 档 Helium $0.21 对 Hydrogen $0.41，便宜一半；多出来的 MINIMAL 档是 $0.15。耗时也差得开，xhigh 每任务 11.2 分钟对 13.8 分钟，输出速度 246 token/秒对 203。

API 里也加了一档，Helium 把 MINIMAL 重新加了回来，官方说法是把延迟敏感的流量路由、分类、摘要，从 3.x Flash 迁过来。那 20%～30% 的成本节省，官方注明是在 medium 档的 live coding 测试里算的。

## 100 万上下文，是三家合用一个池子

![1M 预算条](/images/gemini-helium/fig3.png)

发布稿写「100 万 token 上下文」，文档里那格写的是 1,048,576 tokens combined，算的是 input、thinking、output 加起来。

单次请求的输出上限是 65,536 token，流式和非流式一样；要写更长，得开 long decodes，上限抬到 1,048,576 减去输入。输出价里含 thinking token，也就是思考本身也按 $7.50 计费。

缓存门槛在 4,096 个 token，共享前缀到这个长度就自动打 95% 折扣，durable 缓存默认开，显式缓存不支持。想手动管缓存的项目，这一项要先改。

## 4 只从名字里拿掉，ID 里还留着

![模型 ID 与思考档位](/images/gemini-helium/fig4.png)

9to5Google 在发布当天写道，Google 把「4」这个代际数字从模型名前拿掉，是统一命名的一部分。翻到 Google Cloud 的模型文档，名字确实都成了元素名；但模型 ID 那一列，只有 Helium 是 gemini-helium。

其余几个还叫 gemini-4-hydrogen、gemini-4-neon、gemini-4-carbon。代码里写死 ID 的人，这次只需要检查一处；文档里的升级指引也直接指向「从 gemini-4-hydrogen 或 Gemini 3.x Flash 升上来」这个场景。

用法上还有两条：MINIMAL 只在 API 提供，Google Antigravity 里没有这一档；把 thinking_budget 传进去会返回 HTTP 400（INVALID_ARGUMENT），得用 thinking_level。

## 同一天，两个页面说了两句不同的话

![可用性](/images/gemini-helium/fig5.png)

发布博客的标题写着「Gemini Helium, available to everyone today」，列了 Gemini API、AI Studio、Antigravity、Gemini app、Gemini for business，以及搜索 AI Mode 里的 Pro 和 Ultra 用户。

Google Cloud 模型页的脚注写的是另一句：Gemini Helium 向 verified enterprise customers in select regions 提供。再往下看模型规格表，Helium 支持的 API 区域只有 global 和 us，eu 那栏写着不支持；Hydrogen 和 Neon 都支持 eu。

两边都没说错，说的是不同入口：消费者和 AI Studio 那一侧开放；Google Cloud 那一侧要企业验证，而且暂时没进欧盟。

## 什么时候别换

项目在 EU 端点、要用显式缓存，或者想拿它做图像/音频生成、Gemini Live API、tuning，文档的建议都是留在 Hydrogen 或 Neon。这几样在 Helium 文档里被明确列为「换别的模型」。

只是想让日常的补丁、重构、跑批量任务便宜一点，Helium 的抓手是把思考档位放在 HIGH 或以下：默认档的 50 分跟 Hydrogen 的最高档打平，还多出一个每任务 $0.15 的 MINIMAL。只把模型名换掉，xhigh 那一行还会贵 5%。

你手上的 agent 现在跑在哪个思考档位？是 SDK 默认的 HIGH，还是自己显式钉了 xhigh？

参考资料：

- Google 官方博客《Gemini Helium: fast AI for high-volume workloads》，2026-12-18
- Google Cloud《Developer's guide to Gemini Helium》
- Google Cloud《Gemini Helium》模型页
- Artificial Analysis：Gemini Helium vs Gemini 4 Hydrogen
- 9to5Google：Google announces 'Gemini Helium' to replace one-month-old Hydrogen
