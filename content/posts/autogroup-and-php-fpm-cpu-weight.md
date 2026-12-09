---
title: "Kernel autogroup and php-fpm CPU weight: no gain"
date: 2026-12-09T11:20:00+08:00
description: "Turning off the kernel's autogroup scheduling, or giving php-fpm ten times the CPU weight of nginx and MariaDB, left every XenForo page tier within -2.2 % to +1.8 %."
tags: ["kernel", "systemd", "php", "benchmark"]
---

nginx, php-fpm and MariaDB each run in their own systemd cgroup, and with the cgroup CPU controller on, the scheduler shares the CPU fairly between the groups rather than between processes. The kernel's autogroup feature adds another grouping layer, by session. On a forum, php-fpm does most of the work on uncached pages, so I tested whether either layer was holding it back.

## The arms

- **base:** `kernel.sched_autogroup_enabled=1`, every service at the default `CPUWeight=100`;
- **noautogroup:** `kernel.sched_autogroup_enabled=0`;
- **phpweight:** `CPUWeight=1000` on php-fpm (set at runtime with `systemctl set-property --runtime`).

Each arm ran six page tiers with wrk over loopback HTTPS: 100 connections, three rounds in rotated order, on a Xeon E-2236 pinned at 3.6 GHz.

| Tier | base | noautogroup | phpweight |
|---|---:|---:|---:|
| guest home (cached) | 147,346 | -2.2 % | -1.9 % |
| guest thread (cached) | 104,831 | +0.5 % | +1.8 % |
| guest home (uncached) | 413 | +0.7 % | -1.2 % |
| guest thread (uncached) | 318 | +0.3 % | +0.3 % |
| member home | 366 | -0.8 % | -1.6 % |
| member thread | 243 | 0.0 % | -0.8 % |

## Result

All differences are within the spread between rounds, so the defaults stay. When php-fpm needs ten cores, nginx needs one and MariaDB two, fair sharing already gives each what it asks for.

One warning if you try this: `systemctl revert` on a unit removes runtime properties, and it also removes every drop-in under `/etc/systemd/system/<unit>.d/`. Back those up first.
