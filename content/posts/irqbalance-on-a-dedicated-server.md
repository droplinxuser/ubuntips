---
title: "irqbalance on a dedicated server: a little faster, worse tail latency"
date: 2026-12-11T20:20:00+08:00
description: "On a 12-thread Xeon whose network queues already had one interrupt per CPU, irqbalance only reshuffled them. One cached tier gained 3 %, but p99 got worse on three tiers."
tags: ["linux", "network", "benchmark"]
---

My setup script's report used to note on every dedicated server without `irqbalance` that network interrupts might sit on too few CPUs. None of my servers run it, so I tested whether they should.

## What irqbalance changed

The Xeon E-2236 test host (6 cores, 12 threads) has an Intel NIC with 12 queues and two NVMe drives. Without irqbalance, the kernel already gives each NIC queue its own CPU: queue 0 on CPU 0, queue 1 on CPU 1, and so on.

After 90 seconds of irqbalance, 20 interrupts had moved: all 12 NIC queues, both NVMe admin queues, the SATA controller and a few PCIe ones. The NIC queues still had roughly one CPU each, in a different order, with two queues now sharing CPU 11.

## The test

XenForo 2.3 on PHP 8.5, clock pinned at 3.6 GHz, three rounds in rotated order, 100 connections for 10 seconds per tier. Before each run without irqbalance, every interrupt went back to its original CPU, since irqbalance's placement stays after it stops. Median req/s with the range, and p99:

| Tier | without | with irqbalance |
|---|---:|---:|
| guest home (cached) | 139,812 [139,382-141,451], 0.90 ms | 141,899 (+1.5 %), 1.56 ms |
| guest thread (cached) | 105,002 [104,499-105,693], 1.33 ms | 108,348 (+3.2 %), 1.06 ms |
| guest home (uncached) | 403, 317 ms | 402 (-0.2 %), 308 ms |
| guest thread (uncached) | 407, 325 ms | 405 (-0.5 %), 321 ms |
| member home | 338, 370 ms | 335 (-0.9 %), 410 ms |
| member thread | 298, 441 ms | 298 (0 %), 480 ms |

* **The cached guest thread gained 3.2 %**, with ranges that don't overlap.
* **p99 got worse** on the cached home page (0.90 to 1.56 ms) and on both member tiers (9-10 %).
* **Uncached pages are equal.**

## Result

My rule is that a change may not make any tier slower or its p99 worse, so irqbalance stays off. The report now speaks up only when a multi-queue NIC really has all its queue interrupts on one CPU, which is the case irqbalance exists for.

One caveat: this is a host whose interrupts were already spread. A server whose NIC queues all land on CPU 0 is a different test, and the new report line will point it out.
