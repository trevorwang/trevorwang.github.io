---
title: "apksim：0.5 GB 内存就能跑安卓 App"
date: 2026-12-16T09:50:11+08:00
draft: false
categories: ["公众号"]
tags: ["Android", "模拟器", "DroidSim"]
summary: "apksim 用 593 MB 的两个引擎包在 Mac 上直接跑安卓 APK，不用 Android Studio：空闲模拟器占 1.06–1.34 GB，带 app 1.14 GB，`am start -W` 499 ms 对 669 ms，NewPipe 首帧 2848 ms。"
cover:
    image: "/images/apksim/cover.png"
    alt: "apksim：0.5 GB 内存就能跑安卓 App"
    relative: false
---

在 Mac 上想看一个安卓 App 跑起来是什么样，过去只有两条路：装 Android Studio 开模拟器，或者插一台真机。模拟器笨重，真机要连，两条路都谈不上随手。

2026 年 12 月 14 日，Android Authority 报道了一个藏在 Android CLI 里的子命令：apksim，也叫 droidsim。开发者 Dylan Roussel 在 X 上演示用它两秒内打开自己的 App，没有模拟器，没有虚拟机，也没有开机过程。

Google 的 Android Studio 产品经理 Steven Jenkins 在 X 上认了这回事，说它是补在 JVM 测试和模拟器之间的那块空缺。

我把它装到这台 M4 的 Mac 上，挑了六个 APK 跑了一遍。它到底是什么，能跑什么，什么时候别指望它。

## 要先把开关打开

本机的 Android CLI 版本 1.1.17205650，`android --help` 里根本没有 apksim 这一项。加上环境变量 `ANDROID_CLI_APKSIM=1`，它才会出现在子命令里，说明这东西还藏在开关后面。

官方没有发布文档。目前能读的，一是开发者 tajchert 在 gist 里那份逆向笔记，二是媒体转述。在 X 上替它背书的 Jenkins 表示，它不打算替换模拟器。

第一次调用要下载一个 277.5 MB 的包，落盘 597 MB，里面最大的是 sysroot 258 MB、WebView 224 MB、host 113 MB。包里那份 DIST 写着 `aosp_tag=android-17.0.0_r1`、`api=37`。

用法就一行：`ANDROID_CLI_APKSIM=1 android apksim -- app.apk`。不给 `--headless` 会开一个窗口；加上 `--headless --timeout 15`，它在 15 秒后退出，返回码 124 表示 App 一直在跑，这条在 CI 里就能当冒烟判据。

![命令速查](/images/apksim/fig4.png)

## 半个 G 的账单

!["一台安卓设备的账单"](/images/apksim/fig1.png)

跑 NewPipe 的时候，进程表上只有两行：`apksim_engine` 496 MB 加 `android-cli` 97 MB，合计 593 MB。第二次量到引擎 509 MB、CLI 101 MB，都在 0.6 GB 以内。

同一台机器上，我装了 Android Emulator 37.3.10，建了一个 API 37 的 AOSP default arm64-v8a 镜像来做对照。它冷启动到开机完成约二三十秒，空闲时 qemu 进程 1.06–1.34 GB。

装上 NewPipe 之后是 1.14 GB。那份被广泛引用的 4.1 GB 来自开发者 tajchert 的测量，用的是带 Google APIs 的镜像，和我的 AOSP 镜像不是一回事。593 MB 只是那个数的 14.5%，但把两个镜像的差距算清楚，才是同一水平线上的比较。

启动这一项有点意外：用 adb 走 `am start -W`，apksim 上 NewPipe 的 TotalTime 是 499 ms，模拟器是 669 ms，再次启动 517 ms。快，但没有量级差。真正拉开距离的是"把一台设备开起来"：模拟器冷启动二三十秒，从快照起也要十秒上下，apksim 没有开机这回事，adbd 模式大概一两秒就能连上。

## 不是虚拟机，是一屋子假服务员

![apksim 内部结构](/images/apksim/fig2.png)

它跑的是真的 AOSP 框架，android-17.0.0_r1，framework.jar 这些是真货，所以 Compose、AndroidX 的行为跟设备对得上。但它跑在 host 编译的 ART 上，进程叫 `apksim_engine`，没有 qemu、没有 guest 内核，也没有 system_server。

系统服务是假的。启动日志写着：注册了 264 个 service，其中 53 个是手写实现，activity、package、window、input、location、wifi、notification 都在名单里，剩下 210 个返回默认值。

渲染走 ANGLE on Metal，GLES 3.0，自带 Chromium 145 的 WebView，APK 里的 arm64-v8a `.so` 直接映射到 host。

还有一句关键的话：`droidsim runs one app per process`。整个进程只跑一个 App，所以任何要绑到别的包上的服务都会绑定失败。这条是后面很多限制的根源。

## 六个 APK 试下来

![四个能跑，一个当场崩](/images/apksim/fig3.png)

View 体系的 NewPipe 和 Aegis 都起来了，NewPipe 首次到界面 idle 2.2 秒，再跑 0.48 秒。Compose 的 ReadYou 也起来了，欢迎页正常渲染，0.52 秒。自己搭的测试 App 0.24 秒。

F-Droid 2.0.0 是唯一的崩：启动即抛 `java.lang.NullPointerException: installer cannot be null`，堆栈落在 ComposeInternal。它一启动就要读安装器信息，而这个字段在 apksim 里是空的。

没签名的 APK 更早一步被拦下：`INSTALL_PARSE_FAILED_NO_CERTIFICATES`，退出码 2。

设备档位也试了一个：`--profile tablet` 起来是 2560×1600 @320dpi 的平板，截图和 `ctl <instance> dump-views` 的 view 树都能拿到。

## 把 adb 接上去

`adbd` 模式让它变成一台 adb 设备：

```
ANDROID_CLI_APKSIM=1 android apksim -- adbd --headless --port 5585 --instance np
adb connect 127.0.0.1:5585
```

连上之后，`getprop ro.build.version.sdk` 是 37，`ro.product.model` 是 droidsim；`adb install`、`pm list packages`、`am start -W` 都正常。`ps` 不支持，返回的是 `not supported by droidsim adbd`。

有个坑：adbd 的默认端口 5555、设备名 emulator-5554，正好跟真模拟器撞。我这边两条一起跑时，`adb devices` 里同时冒出 emulator-5554 和一个 offline 的 5556。多实例记得显式 `--port` 配 `adb -s`。

测试里可以用 `getprop ro.droidsim` 拿到 1，再拿它做 `assumeFalse`，把依赖 Play 服务的那几条跳过去。

gist 里那组实测是：一套 27 个 instrumented 测试，apksim 14 个通过，模拟器 20 个，差的那 6 个分别卡在 Play 服务、网络开关、后台生命周期和 deeplink 上；单条 Compose journey 1.8 秒对 5.4 秒。

## 别指望它做这些

它没有 Google Play 服务，也没有摄像头和真 GPS；权限默认给好，没有授权弹窗；adbd 模式只有手机档；WebView 在 instrument 模式下拿不到；跨包 UI Automator 不行；只支持 macOS arm64 和 Linux x86_64，Windows、Intel Mac 直接被拒。

Jenkins 的说法很直接：用两个工具，apksim 给速度和中等保真，模拟器继续投更高的保真。它补的是 JVM 测试和模拟器之间那一层，不是给普通用户"在 Mac 上跑安卓 App"的路。

日常那些靠 Play 服务的 App，在这上面依然跑不起来。

对写 Android 的人来说，它更像一台随叫随到的"看界面设备"：改完一行 Compose 想立刻看一眼、CI 里跑个启动冒烟、或者让 agent 自己点屏幕截个图，不用等模拟器开机。

现在手机上的验证你走哪一层？JVM 单测、Robolectric、模拟器，还是真机？如果 apksim 能在一两秒内塞进这套流程，你会把哪一类检查挪给它？
