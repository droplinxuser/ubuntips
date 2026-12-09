---
title: "Centrifugo at 10,000 sockets: first check the load generator"
date: 2026-12-09T11:05:00+08:00
description: "A WebSocket benchmark looked like a 50x regression until the client turned out to be one saturated Node thread. With four client threads, Centrifugo behind nginx delivers every message to 10,000 sockets at 7.9 ms median, and Go's GC setting makes no difference."
tags: ["centrifugo", "websocket", "nginx", "benchmark"]
---

My setup script runs [Centrifugo](https://centrifugal.dev) behind nginx for a XenForo add-on that pushes new posts to open threads. This cycle I measured it again, and the first numbers were alarming.

## The false regression

The test opens N member sockets through nginx (TLS, the same path as a browser), each on one of 20 thread channels plus its own personal channel. It then publishes 100 thread messages and 20 personal messages a second for 60 seconds. At 10,000 sockets the median delivery took 1.9 seconds, against 36 ms in an earlier run. At 20,000 sockets, 10 % of the messages were lost and thousands of sockets closed with code 3012 ("no pong").

`top` showed the cause: the load tool ran one worker thread at 113 % CPU, while Centrifugo used 89 % and nginx 80 %. The tool sizes itself at one thread per 10,000 sockets, and Node 22 cannot keep up from one thread. With `--workers 4`:

| Sockets | p50 | p99 | Delivered |
|---:|---:|---:|---:|
| 4,000 | 3.3 ms | 6.2 ms | 100 % |
| 10,000 | 7.9 ms | 16.8 ms | 100 % |

This is better than the earlier 36 ms, which was probably limited by the client too. Straight to Centrifugo without nginx (one round), 10,000 sockets gave 5.6 / 11.0 ms. So TLS and the proxy hop add about 2.4 ms to the median.

## Go's garbage collector

Centrifugo is a Go program, so I tried `GOGC=200` and `400` (fewer collections, more memory), three rounds each in rotated order:

| GOGC | 10k p50 | 10k p99 |
|---:|---:|---:|
| 100 (default) | 8.0 ms | 17.1 ms |
| 200 | 8.0 ms | 17.1 ms |
| 400 | 8.0 ms | 17.2 ms |

## Result

Nothing to change in Centrifugo; the default stays. The lesson is about the client: when latency jumps by an order of magnitude, look at the load generator's CPU before blaming the server.
