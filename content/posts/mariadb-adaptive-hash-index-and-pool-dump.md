---
title: "MariaDB's adaptive hash index and buffer-pool dump on a forum"
date: 2026-12-09T11:10:00+08:00
description: "Turning on InnoDB's adaptive hash index made updates 12.9 % slower and did nothing for lookups. Dumping the whole buffer pool at shutdown instead of a quarter made no difference after a restart."
tags: ["mariadb", "innodb", "benchmark"]
---

Tuning guides often recommend these two InnoDB settings, so I measured them on a XenForo test forum: MariaDB 11.8, Xeon E-2236, two NVMe drives in RAID0, clock pinned at 3.6 GHz.

## Adaptive hash index

The adaptive hash index builds in-memory hash lookups for index pages that get read a lot. MariaDB has had it off by default since 10.5. I toggled it at runtime and ran `mariadb-slap` (64 clients, one million queries) three times in rotated order. Times in seconds, lower is better:

| Load | off | on |
|---|---:|---:|
| primary-key reads | 5.96 | 5.96 |
| mixed reads and writes | 11.88 | 11.90 |
| inserts | 14.54 | 14.52 |
| updates | 20.20 | 22.81 (+12.9 %) |

Lookups didn't get any faster, and updates got slower because the hash has to be kept in step with the data.

## Buffer-pool dump at shutdown

`innodb_buffer_pool_dump_pct` controls how much of the buffer pool InnoDB records at shutdown and reloads on start. My script sets 25 %. To test 100 %, I warmed the pool with member traffic, restarted MariaDB, and measured member thread pages for the first 10 seconds afterwards. Four rounds, alternating which setting went first:

| Dump | req/s | p99 |
|---:|---:|---:|
| 25 % | 256 | 421-435 ms |
| 100 % | 256 | 421-431 ms |

There just isn't much to reload. The forum's InnoDB data is 179 MB, and both reloads finished within a second of startup, from NVMe. These pages also lean on the query cache and Valkey, not only the buffer pool.

Both settings stay where they were: adaptive hash index off, dump at 25 %. On a database much bigger than its buffer pool, or on slower disks, the dump percentage could still matter.
