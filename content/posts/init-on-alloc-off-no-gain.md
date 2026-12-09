---
title: "Turning off the kernel's page zeroing gained nothing on a forum"
date: 2026-12-09T16:30:00+08:00
description: "A profile put the kernel's page zeroing at 3.5 % of nginx's CPU on cached pages, so I booted with init_on_alloc=0. Every XenForo page tier and every MariaDB load stayed within the run-to-run spread."
tags: ["kernel", "nginx", "mariadb", "benchmark"]
---

Ubuntu builds its kernel with `CONFIG_INIT_ON_ALLOC_DEFAULT_ON`. Every page the kernel hands out gets filled with zeros first, so no process or kernel bug can read what the page held before. When I profiled nginx serving cached forum pages, the function that does the zeroing, `kernel_init_pages`, showed up at 3.5 % of the workers' samples. My setup script already boots its hosts with `mitigations=off`, so I wanted to know whether `init_on_alloc=0` should go in next to it.

## How I tested it

The kernel only reads the setting at boot, so each arm needed its own boot. A GRUB drop-in added `init_on_alloc=0` (or was removed) and the host rebooted. After each boot I checked the kernel log for `mem auto-init: ... heap alloc:off` or `on`, pinned the clock at 3.6 GHz, logged in the bench accounts and ran 80 seconds of uncached traffic to warm OPcache, the JIT and MariaDB.

Then came the six page tiers (wrk over loopback HTTPS, 100 connections, 10 s each) and `mariadb-slap` (64 clients, one million queries per load). I did five rounds with the order alternating, on a Xeon E-2236 with `mitigations=off` in both arms.

| Tier | default (on) | `init_on_alloc=0` | p99 on / off |
|---|---:|---:|---:|
| guest home (cached) | 147,130 | 147,371 (+0.2 %) | 0.78 / 0.86 ms |
| guest thread (cached) | 106,521 | 107,170 (+0.6 %) | 1.20 / 1.21 ms |
| guest home (uncached) | 409 | 413 (+1.0 %) | 304 / 307 ms |
| guest thread (uncached) | 302 | 300 (-0.7 %) | 466 / 476 ms |
| member home | 358 | 361 (+0.8 %) | 370 / 375 ms |
| member thread | 232 | 231 (-0.4 %) | 632 / 626 ms |

Requests a second are the median of five boots. Boots of the same arm differed from each other by more than the two arms differed: with zeroing on, the cached home page ranged from 141,351 to 150,185. MariaDB looked the same (seconds, on / off): inserts 13.60 / 13.73, updates 20.25 / 20.37, mixed 12.02 / 12.06, key lookups 5.86 / 5.75. nginx used 0.049 ms of CPU per cached page in both arms.

## Keeping the default

There was no gain anywhere, so the kernel default stays and the script won't add the option. A 3.5 % share in a profile is time a function spent on the CPU. Removing it doesn't give the server that much more throughput, and here it gave back nothing I could measure. The zeroing costs nothing to keep and still protects against reading stale memory.
