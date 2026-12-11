---
title: "Removing cpufrequtils: no speed lost, two warnings gone"
date: 2026-12-11T20:00:00+08:00
description: "cpufrequtils only repeated the CPU governor my setup script already sets, and logged two systemd warnings on every reload. Removing it changed nothing measurable on a Xeon test host."
tags: ["linux", "cpu", "benchmark"]
---

Fourteen of my servers still had the `cpufrequtils` package, most of them from provisioning done before my setup script managed the CPU governor. Its whole configuration on every one of them was `GOVERNOR="performance"`, which the script's own `setup-cpu-governor.service` already sets at boot.

The package ships only old SysV init scripts. systemd warns about those on every `daemon-reload`: two lines each time ("lacks a native systemd unit file"), up to 64 lines in two days on one server.

## The test

A Xeon E-2236 test host running XenForo 2.3 on PHP 8.5, with the clock pinned at 3.6 GHz. Three interleaved rounds compared the package installed and configured as on the live servers ("legacy") against the package removed ("retired"). Median req/s with the range, and p99:

| Tier | legacy | retired |
|---|---:|---:|
| guest home (cached) | 111,043 [110,318-113,416], 1.57 ms | 112,109 (+1.0 %), 1.16 ms |
| guest thread (cached) | 84,330 [83,302-84,611], 1.40 ms | 83,496 (-1.0 %), 1.77 ms |
| guest home (uncached) | 396, 341 ms | 395 (-0.3 %), 339 ms |
| guest thread (uncached) | 391, 360 ms | 389 (-0.5 %), 316 ms |
| member home | 327, 411 ms | 328 (+0.3 %), 422 ms |
| member thread | 285, 486 ms | 287 (+0.7 %), 493 ms |

Every tier is within ±1 %, with overlapping ranges. A hash of the CPU frequency settings in sysfs (governor, energy preference, minimum and maximum speed for every CPU) was identical in both arms, after the real removal, and after a reboot.

## What the script does now

From 1.22.66 the governor step removes `cpufrequtils` only when three things hold:

* the native governor service is enabled;
* `/etc/default/cpufrequtils` holds nothing but `GOVERNOR="performance"`;
* the file was absent or identical before the script's first run, or the script installed the package itself.

A file with speed limits or another governor keeps the package and gets a review line in the report instead. The sysfs settings are compared before and after the removal, and the governor service is restarted if anything moved.

On the test host the removal took the warnings from two per reload to zero, and the governor came back as `performance` after a reboot.
