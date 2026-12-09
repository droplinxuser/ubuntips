---
title: "Centrifugo on its memory engine or on Valkey"
date: 2026-12-02T19:55:00+08:00
description: "I tried running Centrifugo on the Valkey my setup script already runs. Centrifugo 6.10.4 couldn't use the unix socket, and over TCP it had a worse tail and lost messages at 10,000 sockets, so the option is gone."
tags: ["valkey", "redis", "xenforo", "performance", "benchmark", "security"]
---

When I added [Centrifugo to my setup script](/posts/centrifugo-at-forum-scale/), it came with two engines. The default keeps channels, presence and history in Centrifugo's own memory. The other, `engine=valkey`, pointed Centrifugo's Redis engine at the Valkey the script already runs for XenForo. The plan was simple: pair Valkey with Centrifugo if that made it faster. It didn't, and `engine=valkey` has now been removed.

## The unix socket never worked

The script runs Valkey on a unix socket only, so the first build of `engine=valkey` handed Centrifugo a `unix://` address. Centrifugo 6.10.4 accepts that address, and then the service failed to start with a `dial tcp ... missing port` error.

It turns out Centrifugo 6.10.4 dials every Redis address over TCP, whatever the address says. In this version there's no way to reach Redis or Valkey over a unix socket at all.

Nothing broke on the server. The script only keeps a new Centrifugo configuration if the service starts and answers `/health`. This one didn't, so the run rolled back to the memory-engine configuration, which carried on serving.

## How I tested it over TCP

I still wanted an answer, so I ran the Redis engine against a throwaway Valkey 9.2.1 on `127.0.0.1:16379` with no persistence, on the test host only, and removed it afterwards. Everything else matched [the load test that set the defaults](/posts/centrifugo-at-forum-scale/):

- Xeon E-2236 test host, Centrifugo 6.10.4 behind nginx with the 8k tunnel buffers
- 4,000 and then 10,000 member sockets through nginx, each on one of 20 thread channels plus its own personal channel
- 100 thread publishes and 20 personal publishes per second for 60 s
- 3 rounds per engine, order rotated each round
- the load generator on the same host

| Engine | 4,000 sockets p50 / p99 | 10,000 p50 / p99 (3 rounds) | 10,000 delivered | Centrifugo CPU at 10k |
|---|---|---|---|---|
| memory | 2.5-2.6 / 4.7 ms | 35-37 / 138, 171, 1,356 ms | 100 % every round | 0.73-0.77 cores |
| Valkey (TCP) | 2.6-2.7 / 4.8-4.9 ms | 7 / 282, 493, 8,799 ms | 100, 100, 96.2 % | 1.01-1.54 cores (+ Valkey 0.05-0.07) |

At 4,000 sockets the two engines are the same within noise.

At 10,000 the Valkey engine had the lower median, 7 ms against 35-37 ms, and that's the only thing it won. Its p99 was worse in every round, by 2-3x in the first two and 6.5x in the third. Centrifugo used up to twice the CPU, plus a little more for Valkey itself. In one round it lost 3.8 % of the messages, while the memory engine delivered every message in every round.

Nobody reading a forum can tell 7 ms from 36 ms when a new post shows up. They can tell when a post arrives seconds late or doesn't arrive, so I'll take the memory engine's tail over Valkey's median.

## Removed, not just left off

My rule for a default is [at least 2 % faster somewhere and slower nowhere](/posts/setup-script-1-22-5-before-and-after/). The Valkey engine isn't faster where it matters, so it was never going to be the default. I removed it as an option as well, for two reasons:

- **The only working path is TCP.** On a real server the script would have to open a TCP port on Valkey. That Valkey has no password, and today it's reachable only through its unix socket. A password-less TCP listener, even on loopback, can be reached by every local process, and I don't want the script creating one.
- **An option nobody should pick still has to be tested.** It would keep a second configuration path, a second rollback case and a second set of tests around for no benefit.

So `setup.sh --centrifugo` now always uses Centrifugo's in-process memory engine, and Valkey stays on its unix socket only.

## This only holds for one node

The memory engine works here because one Centrifugo serves every socket. With two or more Centrifugo nodes, a message published on one node has to reach sockets on the others. That needs a shared broker such as Redis or Valkey, which the memory engine can't provide.

I don't run that. My largest boards peak near 10,000 members online, and one node handles that, as the table shows. If a board ever outgrows one node the question comes back, and I'd measure it again on whatever Centrifugo version is current then.

## What I didn't measure

- **Valkey over a unix socket.** Centrifugo 6.10.4 can't use one. A later version that dials unix sockets properly could change the result, and I'd re-run the A/B then.
- **More than three rounds.** The p99 at 10,000 varied a lot between rounds for both engines (138 to 1,356 ms for memory). Three rounds are enough to show which engine has the worse tail, but not to pin down a number for it.
- **A separate load generator.** It ran on the same host, competing for the same CPUs, as in the earlier load test. That probably inflates the 10,000-socket numbers for both engines.
- **AMD.** Everything ran on the Xeon. Nothing ran on the AMD EPYC 7401P (Zen 1) server.
- **More than one node.** That's where a broker is required, and I don't run it.
