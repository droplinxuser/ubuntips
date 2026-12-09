---
title: "Turning off the kernel's page zeroing: no gain on a forum"
date: 2026-12-09T16:30:00+08:00
description: "Ubuntu's kernel zeroes every page it allocates, and a profile put that at 3.5 % of nginx's CPU on cached pages. Booting with init_on_alloc=0 left every XenForo page tier and every MariaDB load within the run-to-run spread."
tags: ["kernel", "nginx", "mariadb", "benchmark"]
---

Ubuntu builds its kernel with `CONFIG_INIT_ON_ALLOC_DEFAULT_ON`: every page the kernel hands out is filled with zeros first, so no process or kernel bug can read what a page held before. A profile of nginx serving cached forum pages put the kernel function that does the zeroing, `kernel_init_pages`, at 3.5 % of the workers' samples. My setup script already boots its hosts with `mitigations=off`, so the question was whether `init_on_alloc=0` should join it.

## The test

The setting is read once at boot, so each arm needed its own boot. A GRUB drop-in added `init_on_alloc=0` (or was removed), then the host rebooted. On each boot I checked the kernel log (`mem auto-init: ... heap alloc:off` or `on`), pinned the clock at 3.6 GHz, logged in the bench accounts and ran 80 seconds of uncached traffic to warm OPcache, the JIT and MariaDB. Then the six page tiers ran (wrk over loopback HTTPS, 100 connections, 10 s each), followed by `mariadb-slap` (64 clients, one million queries per load). Five rounds, the order alternating, on a Xeon E-2236 with `mitigations=off` in both arms.

| Tier | default (on) | `init_on_alloc=0` | p99 on / off |
|---|---:|---:|---:|
| guest home (cached) | 147,130 | 147,371 (+0.2 %) | 0.78 / 0.86 ms |
| guest thread (cached) | 106,521 | 107,170 (+0.6 %) | 1.20 / 1.21 ms |
| guest home (uncached) | 409 | 413 (+1.0 %) | 304 / 307 ms |
| guest thread (uncached) | 302 | 300 (-0.7 %) | 466 / 476 ms |
| member home | 358 | 361 (+0.8 %) | 370 / 375 ms |
| member thread | 232 | 231 (-0.4 %) | 632 / 626 ms |

Requests a second, median of five boots. The spread between boots of the same arm was larger than any difference between the arms: the cached home page ranged from 141,351 to 150,185 with zeroing on. MariaDB was the same (seconds, on / off): inserts 13.60 / 13.73, updates 20.25 / 20.37, mixed 12.02 / 12.06, key lookups 5.86 / 5.75. nginx used 0.049 ms of CPU per cached page in both arms.

## Result

No gain anywhere, so the kernel's default stays and the script does not add the option. A 3.5 % share in a profile is time a function was on the CPU, not throughput the server would get back; here it got back nothing measurable. Keeping the zeroing costs nothing and still protects against reading stale memory.
