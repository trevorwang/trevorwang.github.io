---
title: "Kotlin 2.5 的全值类，在我机器上没变快"
date: 2026-12-03T07:10:29+08:00
draft: false
categories: ["公众号"]
tags: ["Kotlin", "JVM", "性能"]
summary: "同样两个 double，全值类比 data class 少 5 个方法、字节码小 21%；20M 个点的同段算术，耗时反而是 +4.6%。"
cover:
    image: "/images/k25-value/cover.png"
    alt: "Kotlin 2.5 的全值类，在我机器上没变快"
    relative: false
---

Kotlin 2.5.0 发布了。官方头条是 Kotlin/Wasm 转为 Stable，但对我这种写 KMP 的人，真正的新东西是全值类（full value classes）：多属性、不可变、不生成 copy 和 componentN。

我在本机编了一遍，先说结论：

- **它是减法不是加法**，同样的字段，全值类比 data class 少 5 个方法、字节码小 21%
- **调用点上它还是对象**，没有被擦除，装箱和判空一样不少
- **速度没变快**，20M 个点的同段算术，全值类中位数比 data class 慢 4.6%，跟摊平数组差着 21.6%

## 实验怎么搭的

环境是 Kotlin 2.5.0 命令行编译器加 JDK 21.0.13.1，一个文件里写三种等价类型，同一个编译单元一起出字节码。

![同一份数据，三种写法](/images/k25-value/fig1.png)

全值类要开 flag，不开直接编不过，编译器给的原话是：

> the feature "full value classes" is experimental and should be enabled explicitly. This can be done by supplying the compiler argument '-Xfull-value-classes'

另一条 flag 叫 `-Xvalhalla-value-classes`，作用是把 Kotlin 值类编成 JVM 值类，官方明确写了要 JDK 28 及以上，编译和执行都要。我这台是 JDK 21，那条路本文测不到。

## 字节码上是实打实的减法

`javap -p` 看两个类，字段完全一样，都是两个 double，差别在方法。

![11 个方法 vs 6 个方法](/images/k25-value/fig2.png)

data class 有 `component1`、`component2`、`copy`、`copy$default`，全值类一个都没有。少掉的不只是几个方法，还有它们背后的字节码：2188 B 对 1729 B，差 459 B。

这是设计出来的：值类实例完全由主构造属性决定，所以编译器不生成 `copy`，也不生成按位置取值的 `componentN`。它只生成 `equals`、`hashCode`、`toString` 这三个。

省下来的方法对应着一条硬约束：**值类不能有主构造之外的字段**。你想加 `length` 这类东西，只能写成 getter，每次现算。官方举的例子就是 `val length get() = Math.sqrt(x*x, y*y)`，不占内存、不进构造、也不参与相等性判断。

换句话说，减掉的不是功能，是把「对象可以偷偷多带一个状态」这条路封住了。data class 做不到这一点：它允许你在构造之外加 `var`，一旦加了，实例就不再由主属性唯一决定。

## 调用点上，inline 和全值类是两回事

这是我认为最值得讲的一处。同样叫「值类」，inline 的和全值的在方法签名里表现完全不同。

![inline 擦成裸类型，全值类还是对象](/images/k25-value/fig3.png)

inline 值类的两个函数，签名里连类型都不见了：`useInline-lc-6ta0(String)`，参数是裸的 `String`；甚至连可空版本 `useInlineNullable-oNwqeZs(String)` 也是 `String`，用 null 表示缺席，没有装箱。

全值类的函数签名是 `useFull(FullPoint)`，货真价实的对象引用，进去先 `checkNotNullParameter` 判空，取字段走虚方法调用。反汇编出来是四条指令：`aload_0`、`invokevirtual getX`、`invokevirtual getY`、`dadd`。

inline 那边对应的可空版本只有三条：`aload_0`、`ifnonnull`、`aconst_null`。中间没有任何对象。

整份 `MainKt` 里 `box-impl` 只出现一次，在 `listOf(id)` 那一行。也就是说装箱没有消失，它只是被推迟到「值必须变成 Object」的那一刻。

哪些时刻属于那一刻：放进任何泛型容器、当成 `Any` 用、存进字段、被 `synchronized` 锁、反射取到。日常代码里最常见的是第一条，一个 `List<InlineUserId>` 就把所有元素装回对象。

所以「值类零开销」这句话要加限定：只在栈上和参数位置上零开销。容器一介入，它跟普通对象没有区别。

## 性能实测：打平，偏慢一点点

光看字节码不够，我写了个粗测：2000 万个点，同一段 `s += x + y`，只换内存布局，每组跑 7 轮取中位数，独立跑三次。

![三种布局的耗时](/images/k25-value/fig4.png)

三次运行的中位数分别是 13.5 / 13.6 / 13.6（data）、14.3 / 14.2 / 14.2（全值类）、10.7 / 10.7 / 10.7（摊平 DoubleArray）。

先说清这套测量的局限：不是 JMH，没有 fork 隔离，没有对 GC 做控制，测的是「同一台机器上三种布局的相对差」，不是绝对性能。能下结论的是量级，不是小数点后两位。

全值类比 data class 慢 4.6%，比摊平数组慢 25%。这个 4.6% 我不打算解释成「全值类更慢」，它是对象数组上的噪声级差异；真正有意义的数字是 21.6%，那是「装箱与不装箱」的差距。

也就是说：**全值类在 JDK 21 上买到的是 API 约束，不是性能**。性能那一栏要等 Valhalla，要等 JDK 28。

## 两个语法边界，我都撞了

第一条：`@JvmInline` 加两个属性，编译器直接拒绝。

> error: @JvmInline value class must have exactly one primary constructor parameter.

第二条更值得注意。官方说了 2.5.20 起 inline 值类会用统一的 `inline` 修饰符变成多平台特性，那 2.5.0 里写 `inline value class R(val x: Double, val y: Double)` 会怎样？

我试了：**能编过，而且悄悄变成全值类**。产出的 `R.class` 有字段、有构造、有 getter，就是没有 `box-impl` 和 `constructor-impl`，跟 `value class` 写出来的一模一样，没有任何警告。

这条如果被当成「inline 也支持多属性」来写，就会在 2.5.20 之后被行为变化打脸。2.5.0 下请把 `inline` 和 `value` 分开写，别指望交叉组合。

## 后面几个版本还排着队

官方在这篇里把路线写得很明确：2.5.20 会带来身份、相等性、捕获这三类诊断的改进，同时让 inline 值类在多平台上用统一的 `inline` 修饰符；更顺手的更新语法（相当于「更好的 copy」）要等 2.6.0。

名字解构（name-based destructuring）在 2.5.0 已经是默认行为，值类按属性名而不是位置解构。这一点我倒是没测出坑，但习惯写 `val (a, b) = p` 的人要留意：顺序改了不会报错，名字对不上才报错。

## 现在值得用吗

如果你的目标是「多字段不可变值 + 少写样板」，值类现在就能用，代价是开一个实验 flag，且 Alpha 阶段不保证兼容。

如果你的目标是性能，两条路都得等：JVM 侧等 JDK 28 加 Valhalla，多平台侧等 2.5.20 的 `inline` 统一。

如果你只是想让 API 不接受裸 `Double`，inline 值类已经足够，而且它在调用点上真的被擦除了，比全值类更彻底。

## 一句话

2.5.0 这次给的不是「更快的值类」，是「能装多个字段的值类」，性能留给了未来的 JVM。

我把整个工程留在本机了，编译产物、javap 输出、三次运行的原始数字都在。你要是想在自己项目里试，注意那两个 flag 会同时影响编译和运行，别在 CI 和本地用不同的 JDK 版本。

你那边 JDK 到 28 了吗？如果你的环境已经能跑 `-Xvalhalla-value-classes`，把数字发我，性能这一节就能补上了。
