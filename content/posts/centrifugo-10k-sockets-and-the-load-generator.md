---
title: "Centrifugo at 10,000 sockets, and a load generator that couldn't keep up"
date: 2026-12-09T11:05:00+08:00
description: "A WebSocket benchmark looked like a 50x regression until I found the client was one saturated Node thread. With four client threads Centrifugo was fine, and changing GOGC did nothing."
tags: ["centrifugo", "websocket", "nginx", "benchmark"]
---

My setup script runs [Centrifugo](https://centrifugal.dev) behind nginx for a XenForo add-on that pushes new posts to open threads. I measured it again this cycle, and the first numbers looked bad.

## A regression that wasn't

The test opens N member sockets through nginx (TLS, the same path a browser takes). Each socket joins one of 20 thread channels plus its own personal channel. Then it publishes 100 thread messages and 20 personal messages a second for 60 seconds. At 10,000 sockets the median delivery took 1.9 seconds. An earlier run had 36 ms. At 20,000 sockets, 10 % of the messages were lost and thousands of sockets closed with code 3012 ("no pong").

`top` gave it away. The load tool was running one worker thread at 113 % CPU, while Centrifugo sat at 89 % and nginx at 80 %. The tool sizes itself at one thread per 10,000 sockets, and Node 22 can't keep up from a single thread. I reran with `--workers 4`:

| Sockets | p50 | p99 | Delivered |
|---:|---:|---:|---:|
| 4,000 | 3.3 ms | 6.2 ms | 100 % |
| 10,000 | 7.9 ms | 16.8 ms | 100 % |

That's better than the earlier 36 ms, which was probably held back by the client too. Connecting straight to Centrifugo without nginx (one round), 10,000 sockets gave 5.6 / 11.0 ms, so TLS and the proxy hop add about 2.4 ms to the median.

## GOGC

Centrifugo is written in Go, so I also tried `GOGC=200` and `400` (fewer collections, more memory), three rounds each in rotated order:

| GOGC | 10k p50 | 10k p99 |
|---:|---:|---:|
| 100 (default) | 8.0 ms | 17.1 ms |
| 200 | 8.0 ms | 17.1 ms |
| 400 | 8.0 ms | 17.2 ms |

No difference, so the default stays and nothing changes in Centrifugo. What I'm taking from this one is about the client side: when latency jumps by an order of magnitude, I check the load generator's CPU before I blame the server.
