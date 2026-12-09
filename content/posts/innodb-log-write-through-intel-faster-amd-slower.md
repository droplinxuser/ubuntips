---
title: "InnoDB log write-through was 19 % faster on one server and 9 % slower on another"
date: 2026-12-08T19:30:00+08:00
description: "MariaDB 11.8's innodb_log_file_write_through made writes 18-19 % faster on a Xeon host and up to 8.6 % slower on an AMD EPYC host, so it stays off."
tags: ["mariadb", "innodb", "performance", "benchmark"]
---

MariaDB 11 has per-file switches for how InnoDB writes its files: buffered or direct, with or without write-through. Write-through opens the file with `O_DSYNC`, so each write is on stable storage by the time it returns and no separate sync call is needed. My setup script sets all four switches off and keeps `innodb_flush_log_at_trx_commit = 2`. All four can be changed at runtime, so I measured them with `SET GLOBAL` and no restart.

Something I hadn't expected: with `innodb_flush_log_at_trx_commit = 2`, MariaDB 11.8 opens the redo log buffered no matter what the configuration says. The error log reports "Buffered log writes", and `innodb_log_file_buffering` reads `ON` even though the script writes `OFF`. So the baseline is buffered log writes plus a sync about once a second, and write-through swaps that for synchronous writes.

## Xeon

The first host was a Xeon E-2236 (6 cores, 12 threads, two enterprise NVMe drives in software RAID 0, clock pinned at 3.6 GHz), running the live server of a seeded XenForo forum. Each arm ran `mariadb-slap` with 64 clients and one million queries per load type, three rounds in rotated order. Times are medians in seconds; lower is better.

| Load | base | data write-through | log write-through | doublewrite=fast |
|---|---:|---:|---:|---:|
| inserts | 14.794 | 14.741 | 12.066 (-18.4 %) | 14.812 |
| updates | 20.178 | 20.118 | 16.316 (-19.1 %) | 20.133 |
| mixed | 11.952 | 11.869 | 11.731 (-1.8 %) | 11.926 |

The three rounds agreed within a few hundredths of a second. Write-through on the data files and `innodb_doublewrite=fast` did nothing. Log write-through was the biggest gain I've measured on this database.

## AMD EPYC

The script doesn't make anything a default unless it's faster, or at least no slower, on both Intel and AMD. The AMD host is an EPYC 7401P with two enterprise NVMe drives of the same generation, also in software RAID. Other people use that machine, so I ran a private MariaDB 11.8 instance in a temporary directory, with its own socket, no network port, the same settings, and pinned to 12 cores the site doesn't use. The instance and its directory were removed afterwards.

| Load | base | log write-through |
|---|---:|---:|
| inserts | 22.921 | 24.888 (+8.6 %) |
| updates | 26.797 | 27.188 (+1.5 %) |
| mixed | 18.483 | 19.823 (+7.2 %) |

Slower on every load.

## Why the two hosts disagree

Both hosts' drives report a write-through cache to the kernel. They have power-loss protection, so a synchronous write doesn't have to wait for the flash, which rules out the drive class as the difference. It could be the CPU and its storage path, the RAID layout, or how a 12-core slice of a 48-thread host copes with 64 clients. Two hosts aren't enough to justify a rule like "turn it on when the disk has power-loss protection".

Durability isn't a concern either way. Each log write is durable when it returns, so write-through is at least as safe as the buffered writes it replaces.

So `innodb_log_file_write_through` stays off. It's one `SET GLOBAL` away if you want to try it on your own hardware. Watch the inserts and the mixed load, since those went in opposite directions here.
