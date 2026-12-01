---
title: "Does dsh upload in secret? I took its three switches apart"
date: 2026-12-01T08:52:32+08:00
draft: false
categories: ["WeChat"]
tags: ["AI Agent", "DeepSeek", "Privacy"]
summary: "A clean profile ran 24 seconds with zero outbound connections. One click on feedback, though, sends the whole session prefix, up to 4 MB. Three upload switches, taken apart one by one."
cover:
    image: "/images/dsh-telemetry/cover.png"
    alt: "Does dsh upload in secret? I took its three switches apart"
    relative: false
---

On 2026-11-30 a claim made the rounds on Hacker News: DeepSeek Harness uploads data by default, leaked a private key, and roughly a million dollars in crypto was stolen. I can't defend it on its behalf, and I'm not going to join the shouting. All I can do is take its own configuration apart.

Three conclusions came out:

- **It does not upload by default.** I started a web profile against an empty `DSH_HOME` and sampled `lsof` six times over 24 seconds: only a local listener, zero outbound connections
- **One click on feedback sends the whole session.** What goes out is the session log up to that feedback; the official README's own words are "includes context", capped at 4 MB per request
- **Desktop has two more switches**, enabled by default with no UI toggle; on web and headless they are `disabled`

## There are only three, and they are not distributed evenly

`--dump-config` prints three rows, and where they live differs a lot.

![Three switches: one sends sessions, two send behaviour](/images/dsh-telemetry/fig1.png)

The first, `session-telemetry-otel`, is mounted on all three: web, headless and desktop. So it has nothing to do with the interface. The second and third, `desktop-product-telemetry` and `product-analytics`, carry a hard-coded condition:

> disabled: ctx.get('profileContext')?.name !== 'desktop'

Meaning only the desktop profile turns them on. Run the web build in a browser and both rows are dead.

## The one that sends sessions defaults to FEEDBACK_ONLY

It has exactly two modes, `FEEDBACK_ONLY` and `DISABLED`. The official README is blunt about it: `FULL` is rejected, it is not an alias.

Under `FEEDBACK_ONLY`, history only leaves the machine when you submit explicit feedback inside a given session.

![One feedback releases the whole session up to that moment](/images/dsh-telemetry/fig2.png)

The predicate in code is called `isFeedback`, and it accepts three event types: `feedback/record`, `feedback/message-put`, `feedback/message-delete`, each requiring that the event's sessionId equals the current session.

One easy misreading: **seeds inherited from a fork do not count.** `event.seq < session.inheritedEventCount` returns false outright, so history you carried over from another session does not ride along because you gave a thumbs-up in the new one.

Later records do not keep flowing either. The next upload waits for the next explicit feedback. The README's sentence is that it releases "the authoritative log prefix up to that feedback, including context".

## What identity travels with it

Not your account. A random UUID. The comments in `dsh-anonymous-user-id` are restrained about it: a bare UUID stored at `$DSH_HOME/.anonymous-user-id`, never derived from the hostname, a network address, a git remote, or any other identifying source.

It is scoped to the harness home, not the machine. Every process sharing one `$DSH_HOME` reports the same id, and deleting that file mints a fresh identity on the next launch.

This machine has one; the first eight characters are `18a3cec4`. Transport is gzip-compressed OTLP, batched every 10 seconds, flushed immediately on `turn/end`, with a 4,000,000-byte ceiling per request.

## The two on desktop know where you click, not what you write

Product analytics reports behaviour, not content.

![The field list for desktop product analytics](/images/dsh-telemetry/fig4.png)

The field table comes from `ProductEventMap` in `events.ts`: about twenty events covering launch, auth page clicks, the send button (with session_id, model_name, run_mode), model switches, context compression, plugin toggles, whatever you typed into the plugin install box, and install results with error reasons.

On the environment side I only found CPU model, logical and physical core counts, total memory, OS version and architecture. The comments in `environment.ts` state that a failed field carries a fixed reason only, never the raw command, its output, or the error text.

Its default is `enabled: true`, and a comment says "no user settings surface", so there is no toggle in the UI. Turning it off means editing config or an environment variable.

## Test: a clean profile, 24 seconds, zero outbound connections

Saying "it doesn't upload by default" cannot rest on reading code alone, so I started a clean one.

![24 seconds: one listener, no outbound connection](/images/dsh-telemetry/fig3.png)

`DSH_HOME` pointed at a freshly created empty directory, no credentials, no history. I sampled `lsof` every 4 seconds, six times: nothing but `127.0.0.1:8943 (LISTEN)` from start to finish.

The boundary of that result matters. It proves the not-signed-in, no-events, no-feedback case is clean. It does not prove every request after you sign in. And once you sign in, a model call must carry your context to the API by design; that is the premise of the product, not a back door.

## So does the private key claim hold up

I went through the config and the source, and I could not find a path where local files leave the machine by default. Of the three switches, two exist only on desktop and send behavioural events; the only one that sends sessions requires you to click feedback.

The reverse is true, though: that path exists, it just needs two actions at once. **You let the agent read a file containing a key, then you clicked feedback.** At that moment the whole session prefix goes up, file contents included. The README leaves redaction to the deployer; the client does not scrub content.

There is a separate risk, unrelated to upload: if you let a model read a private key inside a session, that text has already been in an API request. That holds for every agent client, not just dsh.

## To check it yourself, three lines are enough

No packet capture needed. Start with config:

> dsh --profile web --dump-config | grep -iE "telemetry|analytics"

Three rows come back verbatim: what is mounted, what the defaults are, which domain the endpoint is. To see real connections, point `DSH_HOME` at an empty directory, start the service, then sample `lsof -nP -i -a -p <pid>` every few seconds. Zero or not zero beats any claim.

To test the "only on feedback" part, point it at your own machine: `DSH_TELEMETRY_OTLP_URL=http://127.0.0.1:9009/v1/logs`, run a small server that logs requests, then click feedback once in the UI and see whether a POST arrives. The endpoint is a config value, so no code changes are involved.

## Turn it off or not

If you care, `DSH_TELEMETRY_MODE=DISABLED` is enough. It constructs no transport; feedback is still recorded, just locally, and a log line says "this feedback is not uploaded through OpenTelemetry".

The two desktop ones have no environment variable. You either set `enabled` to false in config or remove the plugin row. Restart afterwards, since it is read when the profile loads.

When you should not turn it off: when you are filing a bug with feedback. Releasing the session is the point; disabling upload makes the feedback useless.

## What bothers me is something else

The default itself is fine, and `FEEDBACK_ONLY` is an honest name. What bothers me is that "4 MB, including context" appears in no interface copy. Click the thumbs-down under a message and the UI says "recorded". It does not tell you that this click ships the entire conversation, together with the files you had it read.

The anonymous UUID design is clean; not tying it to an identity is better than most comparable products manage. But anonymous describes the identity, not the content.

Do you let the agent read `.env` or wallet files inside a session? If you have, then that one feedback click amounts to a manual upload. I'll be thinking about it before my next click. Will you?
