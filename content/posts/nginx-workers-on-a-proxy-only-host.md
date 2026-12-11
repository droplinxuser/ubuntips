---
title: "nginx workers on a proxy-only server: more isn't better"
date: 2026-12-11T20:10:00+08:00
description: "A 4-thread reverse proxy with 4 nginx workers served 60 % more cache hits when saturated, but its p99 got 2.7 times worse. At normal load the two settings are the same."
tags: ["nginx", "benchmark"]
---

My setup script gives nginx two workers per three CPUs. The reason was that every extra worker competes with PHP and MariaDB for the same cores. Some of my servers are only reverse proxies in front of an origin, with no PHP and no database. A 4-vCPU proxy runs 2 workers, so I tested whether it should run 4.

## The test

On the Xeon E-2236 test host, clock pinned at 3.6 GHz, I ran a copy of the proxy configuration on its own address:

* the proxy on 4 hardware threads (2 cores with their siblings);
* a private static origin on 4 other threads;
* `wrk` on the remaining 4.

Two arms, 2 and 4 workers, 5 rounds in rotated order, each tier for 15 seconds. "hit" requests come from the proxy cache; "bypass" requests carry a member cookie and go to the origin.

**Saturated:**

| Tier | 2 workers req/s | p99 | 4 workers req/s | p99 |
|---|---:|---:|---:|---:|
| hit, 200 connections | 33,383-36,593 | 6.4 ms | 55,458-56,166 | 17 ms |
| hit, 1000 connections | 31,809-32,259 | 36 ms | 51,120-51,914 | 53 ms |
| bypass, 200 connections | 12,750-17,448 | 38 ms | 15,636-25,710 | 35-67 ms |

**Light load:**

| Tier | 2 workers req/s | p99 | 4 workers req/s | p99 |
|---|---:|---:|---:|---:|
| hit, 10 connections | 21,050-21,421 | 0.47 ms | 21,175-21,593 | 0.46 ms |
| hit, 50 connections | 40,895-44,437 | 2.1 ms | 35,202-51,007 | 2.3 ms |
| bypass, 10 connections | 15,269-17,617 | 3.3 ms | 15,564-20,035 | 3.4 ms |

* **Saturated, 4 workers serve 55-60 % more cache hits**, but the p99 is 2.7 times worse (6.4 to 17 ms). Two workers per two physical cores already keep them busy; the extra workers share those cores with their SMT siblings.
* **At 10 connections they're identical.**
* **At 50 connections, 4 workers are unstable:** 2 of 5 rounds were 20 % slower, with only a quarter of the proxy's CPU time used.
* **Bypassed requests** are limited by the origin and too noisy to call.

## Result

No change. My rule is that a change may not make any tier slower or its p99 worse, and 4 workers do both. Below saturation they gain nothing; only a proxy that is pinned at 100 % CPU would see the extra throughput, and it would pay for it in tail latency. The code comment now explains the proxy-only case with these numbers.
