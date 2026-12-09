---
title: "Kernel autogroup and php-fpm CPU weight made no difference"
date: 2026-12-09T11:20:00+08:00
description: "I turned off the kernel's autogroup scheduling, then gave php-fpm ten times the CPU weight of nginx and MariaDB. Every XenForo page tier stayed within -2.2 % to +1.8 %."
tags: ["kernel", "systemd", "php", "benchmark"]
---

nginx, php-fpm and MariaDB each get their own systemd cgroup. With the cgroup CPU controller on, the scheduler splits CPU time fairly between those groups, not between processes. The kernel's autogroup feature then adds another layer of grouping, by session. On a forum most of the work on uncached pages is php-fpm's, so I wanted to know if either layer was holding it back.

I ran three arms:

- **base:** `kernel.sched_autogroup_enabled=1`, every service at the default `CPUWeight=100`;
- **noautogroup:** `kernel.sched_autogroup_enabled=0`;
- **phpweight:** `CPUWeight=1000` on php-fpm (set at runtime with `systemctl set-property --runtime`).

Each one ran six page tiers with wrk over loopback HTTPS, 100 connections, three rounds in rotated order, on a Xeon E-2236 pinned at 3.6 GHz.

| Tier | base | noautogroup | phpweight |
|---|---:|---:|---:|
| guest home (cached) | 147,346 | -2.2 % | -1.9 % |
| guest thread (cached) | 104,831 | +0.5 % | +1.8 % |
| guest home (uncached) | 413 | +0.7 % | -1.2 % |
| guest thread (uncached) | 318 | +0.3 % | +0.3 % |
| member home | 366 | -0.8 % | -1.6 % |
| member thread | 243 | 0.0 % | -0.8 % |

Every difference sits inside the spread between rounds, so I kept the defaults. It makes sense in hindsight: when php-fpm wants ten cores, nginx one and MariaDB two, fair sharing already gives each of them what it asks for.

If you try this yourself, be careful with `systemctl revert`. It removes the runtime properties, but it also removes every drop-in under `/etc/systemd/system/<unit>.d/`. Back those up first.
