---
title: "TinyASR hands-on: a 36 MB Chinese speech model that loses to its own users"
date: 2026-12-26T07:48:04+08:00
draft: false
categories: ["WeChat"]
tags: ["TinyASR", "Speech Recognition", "Rust"]
summary: "A 36 MB TinyASR is 4 to 8 times faster than whisper and uses a fifth of the memory, but it drops whole sentences when the utterance is only a few seconds long."
cover:
    image: "/images/tinyasr/cover.png"
    alt: "TinyASR hands-on: a 36 MB Chinese speech model that loses to its own users"
    relative: false
---

On the morning of December 26 I installed something called TinyASR, hoping to replace the whisper setup that transcribes voice notes on this machine.

The arithmetic was tempting: whisper large-v3-turbo is 1.55 GB and needs 1.5 to 2.8 seconds for a four-second voice clip on this M4. TinyASR's Chinese pack is 36 MB and returns in 0.3 seconds, four to eight times faster. After the first batch of comparisons I was ready to declare the swap done. Then I ran four real voice notes through both, and both broke, just not in the same place.

## Installation took two minutes

`uv tool install --python 3.12 --no-build tinyasr` installs in seconds and leaves a CLI on the PATH; one `tinyasr transcribe` call and you are running. The first `--model zh` run pulls two files, a 37,248,441-byte recognizer and a 1.9 MB Silero VAD.

Models are packaged per language family: `tinyasr models` lists about forty of them, Chinese alone, Cantonese alone, and English nowhere by itself, riding along in a multilingual pack such as `en-es-it-pt`. The version tag is a format code (TZF7), not a weight version, so the checksum is what identifies the file.

The CLI exposes `transcribe` and `stream`. The latter reads 16 kHz mono PCM from stdin and caps a session at five minutes; file transcription loads the whole recording into memory and does not accept a URL.

## Where the two chains differ on the same audio

![Hands-on comparison of TinyASR zh against whisper large-v3-turbo on four real voice notes and one concatenated long clip](/images/tinyasr/fig1.png)

The sample is eight voice notes cached from Feishu plus one 107-second concatenated clip. The clearest one is a 3.2-second clip: whisper large-v3-turbo spends 2.77 seconds and returns “finish the video for me, okay.”; TinyASR zh spends 0.29 seconds and returns “ah, make the complete video for me.”

Both are wrong, and wrong in different places. The 10.8-second clip is half right on each side: whisper writes a personal name as “Zhang Xingge”, TinyASR writes it as “jiaotang ge” (church brother), and neither catches the name the speaker actually used.

What stopped me were three short utterances, around four seconds each. On one, whisper hears “so dangerous” while TinyASR hears “keep that one”. On the second, whisper's “try chapter two instead” becomes “20 percent is all that one” in TinyASR. On the third, “sync it to the knowledge base and the blog” turns into “rebroadcast it” in whisper and “cheese country” in TinyASR.

The second is a whole sentence gone. TinyASR emits nothing until 1.44 seconds in, misses the first 1.4 seconds entirely, and the meaning flips. Give the same file to whisper and it is correct within three seconds. The third one breaks both ways, one error each, so neither side comes out clean.

Long audio is the opposite story. On a 107-second concatenated clip whisper takes 7.11 seconds and TinyASR 3.76 seconds (6.41 single-threaded), and both transcripts hold up.

## Memory: 2.0 GB against 372 MB

![The measured numbers for both chains: model size, peak memory, real-time factor and one transcription](/images/tinyasr/fig2.png)

Peak memory comes from `/usr/bin/time -l` maximum resident set size, decoding dependencies included: whisper-cli 2.0 GB, TinyASR 372 MB. Real-time factor, computed on the 107-second clip, is about 15× for whisper and about 28× for TinyASR on four threads.

The README advertises 155× on Apple Silicon (M5 Pro, four threads). I could not reproduce that on this M4. The gap may come from test conditions that were never published, or from my Chinese clip being harder work for the model.

## Three details you cannot skip

![Three gotchas in TinyASR: Traditional by default, an explicit zh-Hans flag, and no prompt injection](/images/tinyasr/fig3.png)

Without `--language`, `--model zh` detects `zh-Hant` and answers in Traditional characters. Passing `--language zh` errors out, because the model only recognises `zh-Hans` and `zh-Hant`. There is also no whisper-style prompt mechanism: the local whisper chain uses a prompt plus a correction table to pull proper nouns back into shape, and TinyASR has no equivalent entry point.

Streaming is not really streaming either: the CLI only takes raw PCM on stdin, so capturing a microphone is your own job, and adding a hotword list means wrapping the output yourself. All three can be worked around, but the workaround costs about as much as writing a thin shell.

## The licence is GPL-3.0

The README states it plainly: the library and the model files are GPL-3.0-or-later, and shipping either inside an app, commercial or not, means open-sourcing your application. Fine for personal use, worth a thought before a product.

## What it is good for, and what it is not

![TinyASR fit check: good for offline drafts, long audio and multilingual clips; poorly suited to short commands, noun-dense Chinese and closed-source shipping](/images/tinyasr/fig4.png)

As a local draft engine it works: 0.3-second latency, 36 MB of model that fits anywhere, a 107-second clip in under four seconds. On a 6.9-second English clip generated with macOS `say`, it matched word for word. On a seven-second Chinese note, whisper turned “sync” into “rebroadcast” while TinyASR got that clip exactly right, punctuation and English capitalisation included.

As a replacement for a voice-command chain it does not work. Commands are a few seconds long, information-dense, and one wrong character bends the whole sentence, which is exactly where the model is least stable.

My conclusion is to keep it as a side channel: let whisper produce the draft, run TinyASR on the same file, and flag the cases where the two disagree. A sample where both fail differently is worth more than running a single chain. The repository is `dkaraush/tinyasr`, created on November 9, 2026, now at 586 stars, last updated December 23. Give it a few more months.

Which transcriber runs on your machine today? If a 36 MB model did the job for you, would you forgive it for missing a whole sentence now and then?
