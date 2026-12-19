---
title: "apksim: Run an Android App in 0.5 GB of RAM"
date: 2026-12-16T09:50:11+08:00
draft: false
categories: ["WeChat"]
tags: ["Android", "Emulator", "DroidSim"]
summary: "apksim ships two engine bundles totaling 593 MB and runs Android APKs straight on a Mac with no Android Studio: an idle instance takes 1.06–1.34 GB, 1.14 GB with an app loaded, `am start -W` reports 499 ms against 669 ms, and NewPipe's first frame lands at 2848 ms."
cover:
    image: "/images/apksim/cover.png"
    alt: "apksim: Run an Android App in 0.5 GB of RAM"
    relative: false
---

If you have ever wanted to see an Android app running on a Mac, there were only two roads: install Android Studio and boot an emulator, or plug in a physical phone. Emulators are heavy, real devices need a cable, and neither feels like something you can do on a whim.

On December 14, 2026, Android Authority reported on a subcommand tucked inside the Android CLI: apksim, also called droidsim. Developer Dylan Roussel demoed it on X opening his own app in under two seconds — no emulator, no virtual machine, no boot sequence.

Google's Android Studio product manager Steven Jenkins acknowledged it on X, describing it as the missing piece between JVM tests and the emulator.

I installed it on this M4 Mac and ran six APKs through it. What it actually is, what it can run, and when not to count on it.

## You have to flip a switch first

The local Android CLI is version 1.1.17205650, and `android --help` does not list apksim at all. Set the environment variable `ANDROID_CLI_APKSIM=1` and the subcommand appears, which tells you the thing is still hidden behind a flag.

There is no official documentation. What you can read today is a set of reverse-engineering notes developer tajchert put in a gist, plus press coverage. Jenkins, who vouched for it on X, says it is not meant to replace the emulator.

The first invocation downloads a 277.5 MB package that lands at 597 MB on disk, the biggest pieces being a 258 MB sysroot, a 224 MB WebView, and a 113 MB host. The DIST file in that package says `aosp_tag=android-17.0.0_r1` and `api=37`.

Usage is a single line: `ANDROID_CLI_APKSIM=1 android apksim -- app.apk`. Without `--headless` it opens a window; with `--headless --timeout 15` it exits after 15 seconds, and a return code of 124 means the app was still running — which is enough to use as a CI smoke test.

![Command cheat sheet](/images/apksim/fig4.png)

## The half-gigabyte bill

!["The bill for one Android device"](/images/apksim/fig1.png)

While NewPipe was running, the process table had exactly two rows: `apksim_engine` at 496 MB plus `android-cli` at 97 MB, 593 MB combined. A second reading gave 509 MB for the engine and 101 MB for the CLI, both under 0.6 GB.

On the same machine I installed Android Emulator 37.3.10 and created an API 37 AOSP default arm64-v8a image for comparison. It takes roughly twenty to thirty seconds to cold-boot to the home screen, and at idle the qemu process sits at 1.06–1.34 GB.

With NewPipe installed it is 1.14 GB. The widely quoted 4.1 GB comes from tajchert's measurement on a Google APIs image, which is not the same thing as my AOSP image. 593 MB is only 14.5% of that figure, but you have to account for the difference between the two images before this becomes a fair comparison.

Startup was a small surprise: going through adb with `am start -W`, NewPipe's TotalTime was 499 ms on apksim versus 669 ms on the emulator, 517 ms on a second launch. Faster, but not by an order of magnitude. What really separates them is "getting a device up": the emulator cold-boots in twenty to thirty seconds and even from a snapshot takes around ten, whereas apksim has no boot at all, and its adbd mode connects in about one to two seconds.

## Not a virtual machine — a house full of fake waiters

![apksim internal structure](/images/apksim/fig2.png)

It runs the real AOSP framework, android-17.0.0_r1 — framework.jar and the rest are genuine — so Compose and AndroidX behave the way they do on a device. But it runs on a host-compiled ART with a process called `apksim_engine`; no qemu, no guest kernel, no system_server.

The system services are fake. The startup log says 264 services were registered, 53 of them handwritten implementations — activity, package, window, input, location, wifi, notification are all on the list — and the remaining 210 return defaults.

Rendering goes through ANGLE on Metal, GLES 3.0, with a bundled Chromium 145 WebView, and the arm64-v8a `.so` files inside an APK map straight onto the host.

One more sentence matters: `droidsim runs one app per process`. The whole process runs a single app, so any service that tries to bind to another package will fail to bind. That is the root of a lot of the limits further down.

## Six APKs, one by one

![Four that run, one that crashes on launch](/images/apksim/fig3.png)

The View-based NewPipe and Aegis both came up, NewPipe reaching interface idle for the first time in 2.2 seconds and 0.48 seconds on a second run. ReadYou, which is Compose, also came up with its welcome screen rendering normally in 0.52 seconds. My own test app: 0.24 seconds.

F-Droid 2.0.0 was the only crash: on launch it threw `java.lang.NullPointerException: installer cannot be null`, with the stack in ComposeInternal. It reads installer info the moment it starts, and that field is empty in apksim.

Unsigned APKs are rejected one step earlier: `INSTALL_PARSE_FAILED_NO_CERTIFICATES`, exit code 2.

I also tried one device profile: `--profile tablet` comes up as a 2560×1600 @320dpi tablet, and both screenshots and the view tree from `ctl <instance> dump-views` work.

## Wiring up adb

`adbd` mode turns it into an adb device:

```
ANDROID_CLI_APKSIM=1 android apksim -- adbd --headless --port 5585 --instance np
adb connect 127.0.0.1:5585
```

Once connected, `getprop ro.build.version.sdk` is 37 and `ro.product.model` is droidsim; `adb install`, `pm list packages`, and `am start -W` all behave. `ps` is not supported and returns `not supported by droidsim adbd`.

One trap: adbd's default port 5555 and device name emulator-5554 collide with a real emulator. When I ran both at once, `adb devices` showed emulator-5554 and an offline 5556 side by side. With multiple instances, set `--port` explicitly and pair it with `adb -s`.

In tests you can read `getprop ro.droidsim` to get 1 and use it for `assumeFalse`, skipping the cases that depend on Play services.

The gist's own measurements: a suite of 27 instrumented tests, 14 passing on apksim and 20 on the emulator, with the 6 missing ones stuck on Play services, network toggling, background lifecycle, and deeplinks; a single Compose journey took 1.8 seconds versus 5.4 seconds.

## Don't expect it to do these

There are no Google Play services, no camera, no real GPS; permissions are granted up front with no consent dialogs; adbd mode only offers the phone profile; WebView is unavailable in instrument mode; cross-package UI Automator does not work; only macOS arm64 and Linux x86_64 are supported, with Windows and Intel Macs rejected outright.

Jenkins puts it plainly: use two tools — apksim for speed and medium fidelity, the emulator for higher fidelity. It fills the layer between JVM tests and the emulator; it is not a route for ordinary users to "run Android apps on a Mac."

The everyday apps that lean on Play services still will not run here.

For people writing Android, it looks more like an on-demand "look at the UI" device: after editing a line of Compose you want to see it right away, or you want a launch smoke test in CI, or you want an agent to click around and take a screenshot — without waiting for an emulator to boot.

Which layer do you use for on-device verification today — JVM unit tests, Robolectric, the emulator, or a real phone? If apksim can slot into that pipeline in a second or two, which kinds of checks would you move to it?
