---
title: "PHP's tracing JIT ran out of traces on XenForo"
date: 2026-12-10T05:00:00+08:00
description: "After 26 million requests, XenForo had used 0.9 MB of a 64 MB JIT buffer. PHP's default trace limits were full. Raising them doubled the compiled code and made every uncached page 2-4 % faster."
tags: ["php", "opcache", "jit", "xenforo", "performance", "benchmark"]
---

I profiled a logged-in XenForo thread page on my Xeon E-2236 test host (PHP 8.5, tracing JIT, 64 MB JIT buffer, 12 PHP-FPM workers). PHP's interpreter took 64 % of the CPU and the JIT's compiled code about 15 %. With a warm JIT, I expected that split to be the other way round.

## The buffer was almost empty

`opcache_get_status()` inside PHP-FPM showed why. After 26 million requests the JIT had used 939 KB of its 64 MB buffer. Hot code wasn't being compiled because the JIT had no room left to start new traces. Three limits govern that, and PHP's defaults are sized for smaller programs:

| Setting | PHP default | Tested |
|---|---:|---:|
| `opcache.jit_max_root_traces` | 1024 | 8192 |
| `opcache.jit_max_side_traces` (per root) | 128 | 512 |
| `opcache.jit_max_exit_counters` | 8192 | 32768 |

A large application like XenForo uses up 1024 root traces early on. After that the JIT stops starting new traces, and everything it hasn't compiled runs in the interpreter for the life of the pool.

With the higher limits, the same traffic compiled 2.0 MB of code instead of 0.9 MB.

## Does it make pages faster?

I ran three arms: PHP's defaults, the 8192 set above, and a 32768 set (1024 side traces, 65536 exit counters). There were three rounds with the order rotated, the clock pinned at 3.6 GHz, and loopback `wrk` with 100 connections for 10 s per tier. Every arm restarted PHP-FPM and warmed up for 40 s, so each one started with an empty JIT buffer. Median req/s, with the range across rounds:

| Tier | PHP defaults | 8192 roots | 32768 roots |
|---|---:|---:|---:|
| guest home, uncached | 408 [404-410] | 417 [413-419] (+2.2 %) | 414 (+1.5 %) |
| guest thread, uncached | 405 [399-407] | 417 [414-419] (+3.0 %) | 415 (+2.5 %) |
| member home | 366 [363-370] | 374 [372-377] (+2.2 %) | 370 (+1.1 %) |
| member thread | 309 [307-312] | 320 [319-324] (+3.6 %) | 317 (+2.6 %) |

On every uncached tier, the 8192 arm's range sits clear of the default's. Member p99 dropped too: from 453 ms to 415 ms on the thread page and from 382 ms to 363 ms on the home page. Cached pages never reach PHP, and they stayed within the noise.

Going further didn't help. At 32768 the numbers fall back slightly, probably because the JIT also starts compiling paths that are rarely taken.

## What changed

My setup script now writes the 8192 / 512 / 32768 limits on hosts with three or more CPUs, the same class of host that already gets its tuned hotness thresholds. A 1-2 CPU host keeps PHP's limits, because there, time spent compiling competes with the single worker that serves requests. The bigger tables cost about 1 MB of shared memory.

If you run a large PHP application with the tracing JIT on, check `opcache_get_status()['jit']` from inside PHP-FPM (the CLI has its own OPcache). If `buffer_free` is still close to `buffer_size` after a day of traffic, the trace limits are a better place to look than the buffer size.
