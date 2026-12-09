---
title: "MariaDB's adaptive hash index and buffer-pool dump on a forum"
date: 2026-12-09T11:10:00+08:00
description: "Turning InnoDB's adaptive hash index on left lookups unchanged and made updates 12.9 % slower. Saving the whole buffer pool at shutdown instead of a quarter made no difference after a restart, because the data reloads from NVMe in under a second."
tags: ["mariadb", "innodb", "benchmark"]
---

Two InnoDB settings that tuning guides often recommend, measured on a XenForo test forum (MariaDB 11.8, Xeon E-2236, two NVMe drives in RAID0, clock pinned at 3.6 GHz).

## Adaptive hash index

The adaptive hash index builds in-memory hash lookups for index pages that are read often. MariaDB turned it off by default in 10.5. I switched it on and off at runtime and ran `mariadb-slap` (64 clients, one million queries) three times in rotated order. Times are seconds, lower is better:

| Load | off | on |
|---|---:|---:|
| primary-key reads | 5.96 | 5.96 |
| mixed reads and writes | 11.88 | 11.90 |
| inserts | 14.54 | 14.52 |
| updates | 20.20 | 22.81 (+12.9 %) |

Lookups gain nothing; updates pay for keeping the hash in step.

## Buffer-pool dump at shutdown

`innodb_buffer_pool_dump_pct` says how much of the buffer pool InnoDB records at shutdown and reloads at start. My script sets 25 %. I tested 100 % by warming the pool with member traffic, restarting MariaDB, and measuring member thread pages for the first 10 seconds after the restart. Four rounds, arm order alternating:

| Dump | req/s | p99 |
|---:|---:|---:|
| 25 % | 256 | 421-435 ms |
| 100 % | 256 | 421-431 ms |

The forum's InnoDB data is 179 MB, and both reloads finished within a second of the start. The pages also rely on the query cache and Valkey rather than on the buffer pool alone.

## Result

Both stay as they are: the adaptive hash index off, the dump at 25 %. On a database much larger than its buffer pool, or on slower disks, the dump setting may still matter.
