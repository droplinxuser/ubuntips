---
title: "What open WebSockets cost a XenForo server"
date: 2026-12-02T21:15:00+08:00
description: "With 4,000 member sockets open through Centrifugo, the forum's pages lost 1.5 to 3.7 % of their requests per second. A 10,000-socket stress run at about 50,000 frames a second cost 27 to 32 %."
tags: ["xenforo", "nginx", "performance", "benchmark"]
---

When I added [Centrifugo to my setup script](/posts/centrifugo-at-forum-scale/), I left a question open. Every change to the script has to pass one gate: no XenForo page tier may lose requests per second or p99. That gate is there so a release can't quietly make the forum slower. Centrifugo doesn't fit it neatly, because it isn't a compiler flag or an nginx option; it's a new opt-in service running next to the forum. What I actually wanted to know is how much the forum gives up while thousands of member sockets are open on the same box.

This post covers the throughput side of that, on the Xeon E-2236 test host. I haven't measured page p99 with sockets open yet.

## How I ran it

I used the same page tiers as every A/B (`loopback-tiers.sh`, 100 connections, 10 s per tier): cached guest home and thread pages, and logged-in member home and thread pages. Each tier ran twice, once with no sockets and once with member sockets held open through nginx by the WebSocket load generator, with publishes going the whole time. Centrifugo was set up as in the [original load test](/posts/centrifugo-at-forum-scale/): the [memory engine](/posts/centrifugo-memory-or-valkey-engine/), the [verified release binary](/posts/centrifugo-release-binary-or-source-build/), and nginx with the 8k tunnel buffers. 3 rounds with the order rotated, clock pinned at 3.6 GHz, medians reported.

The load generator holding the sockets ran on the same 12-thread box as nginx, PHP, MariaDB and Centrifugo, so its CPU time counts against the pages. On a real forum the sockets come from members' browsers, not from a process on the server. Every drop below is therefore an upper bound on what Centrifugo itself costs.

## 4,000 sockets, a normal peak

4,000 sockets is a normal peak for my largest boards, and 10,000 is about the most they reach. One socket is one open member tab; guests never connect. I used 5 thread and 5 personal publishes per second, ten messages a second.

Every message was delivered, at a p50 of 3 ms and a p99 of 12 ms.

| Tier | no sockets (req/s) | 4,000 sockets (req/s) | change |
|---|---:|---:|---:|
| guest home (cached) | 144,261 | 142,090 | -1.5 % |
| guest thread (cached) | 106,975 | 104,359 | -2.4 % |
| member home | 351 | 338 | -3.7 % |
| member thread | 232 | 228 | -1.7 % |

At a normal peak the pages lost 1.5 to 3.7 % of their requests per second, load generator included.

## 10,000 sockets under stress

To see where the box runs out, I repeated it at 10,000 sockets with the original load test's publish rate: 100 thread and 20 personal publishes per second. With each thread publish fanned out to that channel's subscribers, that's about 50,000 WebSocket frames a second through nginx.

| Tier | no sockets (req/s) | 10,000 sockets (req/s) | change |
|---|---:|---:|---:|
| guest home (cached) | 145,400-147,738 | 95,791-107,821 | about -27 % |
| member home | 338-339 | 222-233 | about -32 % |

That's a big drop, but it's twelve threads running nginx, PHP-FPM, MariaDB, Centrifugo and a load generator pushing 50,000 frames a second all at once, and the pages lose whatever the rest takes. I don't count it as a regression. On a host without `--centrifugo` nothing changes at all: there's no unit, no nginx location and no booked memory.

## Why I let it through the gate

The gate is about whether a change makes the same work slower. Hosts without `--centrifugo` don't run the service, so for them nothing is different. A host with it is doing more work, and the real question there is whether the cost is acceptable. At a realistic peak it's under 4 % with a pessimistic rig. At twelve times the realistic publish rate and 2.5 times the sockets it's about a third, which shows where this box's capacity ends.

## Planning for it

Size for peak members online, not total members. `conns=auto` plans 10,000, and `conns=N` plans more. That number sets file limits, nginx's connection table and the memory booking.

Watch the delivery rate as well as the socket count. Each open socket costs about 43 KB in Centrifugo and 29 KB in nginx, from the [original load test](/posts/centrifugo-at-forum-scale/). The frames delivered are roughly posts per second times the subscribers of each thread. Ten publishes a second to 4,000 sockets cost the pages 1.5 to 3.7 %; 120 a second to 10,000 sockets, about 50,000 frames, cost 27 to 32 %.

A hot thread means more frames. A thread with thousands of readers and replies arriving every second produces far more frames than the same members spread over quiet threads. I didn't benchmark one thread against many; that's just the arithmetic of fan-out.

If a board really runs at that rate, lowering the socket limit isn't the fix, since it cuts members off. More cores are the likely answer, but I haven't tested a bigger box.

## Not measured yet

- Sockets and rate separately. The stress run raised the socket count (4,000 to 10,000) and the publish rate (10 to 120 a second) together, so I can't split the cost between them. A run with 10,000 idle sockets and one with 4,000 sockets at 120 publishes a second would settle it.
- A load generator on a separate machine. Every drop above includes its CPU, so the real cost should be lower, by an amount I don't know.
- Thread pages at 10,000. The stress run only recorded the guest home and member home tiers.
- p99 for the page tiers. This compared requests per second only, and the gate covers p99 too.
- Cloudflare or a front proxy. Everything here was on the origin over loopback.
- AMD. Everything ran on the Xeon; nothing ran on the AMD EPYC 7401P (Zen 1) server.
