---
title: "MariaDB: a 1 GB redo log and the adaptive hash index, checked again"
date: 2026-12-10T18:10:00+08:00
description: "Neither a 1 GB redo log nor the adaptive hash index made MariaDB 11.8 faster for a 100,000-post XenForo forum. The adaptive hash index made updates 10-14 % slower on both a Xeon and an AMD EPYC."
tags: ["mariadb", "xenforo", "benchmark"]
---

Part of this cycle was finding more speed in MariaDB's IO. I tried the two settings that looked most promising for a forum database, on both test machines.

## Setup

MariaDB 11.8 with my setup script's settings, holding a XenForo 2.3 forum seeded with 100,400 posts (177 MB). `mariadb-slap` with 64 clients and a million queries per load. Seconds, lower is better; three rounds on the Xeon E-2236, four on the AMD EPYC 7401P, in rotated order:

| Load | Xeon base | redo 1 GB | AHI on | AMD base | redo 1 GB | AHI on |
|---|---:|---:|---:|---:|---:|---:|
| write | 14.45 | 14.35 (-0.7 %) | 14.51 (+0.4 %) | 20.54 | 20.32 (-1.1 %) | 20.54 |
| update | 20.15 | 19.97 (-0.9 %) | 22.91 (+13.7 %) | 21.16 | 20.88 (-1.3 %) | 23.21 (+9.7 %) |
| mixed | 11.90 | 11.89 | 11.91 | 17.30 | 17.43 (+0.8 %) | 17.39 |
| key | 5.99 | 5.96 (-0.5 %) | 6.18 (+3.2 %) | 8.35 | 8.35 | 8.19 (-1.9 %) |

## Redo log

A bigger redo log lets InnoDB delay checkpoints, which helps write-heavy loads. Here it moved every load by about 1 % in both directions, inside the noise. The script's [current redo sizing](/posts/mariadb-redo-log-floor-for-small-databases/) stays.

## Adaptive hash index

The adaptive hash index builds a hash table over index pages that are read often. In theory that speeds up key lookups. In practice it took 14 % longer to run the updates on the Xeon and 10 % longer on AMD, because every change to an indexed page also has to update the hash. Key reads changed by only a few percent, slower on one machine and faster on the other. It stays off, as [the last test found](/posts/mariadb-adaptive-hash-index-and-pool-dump/).

## Why reads don't need help

The buffer pool is 185 MB for a 177 MB database, and its hit rate was 99.98 %: reads almost never touch the disk. What's left is write IO. I didn't try `innodb_doublewrite=fast`, because it gives up protection against torn pages after a crash.
