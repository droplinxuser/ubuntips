---
title: "InnoDB log write-through: 19 % faster on one server, 9 % slower on another"
date: 2026-12-08T19:30:00+08:00
description: "MariaDB 11.8's innodb_log_file_write_through cut mariadb-slap write and update times by 18-19 % on a Xeon test host, and made them up to 8.6 % slower on an AMD EPYC host with the same class of NVMe drive. It stays off."
tags: ["mariadb", "innodb", "performance", "benchmark"]
---

MariaDB 11 has per-file switches for how InnoDB writes its files: buffered or direct, and with or without write-through. Write-through opens the file with `O_DSYNC`, so each write is on stable storage when it returns and no separate sync call is needed. My setup script writes all four switches off and keeps `innodb_flush_log_at_trx_commit = 2`. All four can change at runtime, so I measured them with `SET GLOBAL` and no restart.

One detail first: with `innodb_flush_log_at_trx_commit = 2`, MariaDB 11.8 opens the redo log buffered whatever the configuration says. The error log reports "Buffered log writes", and `innodb_log_file_buffering` reads `ON` although the script writes `OFF`. So the baseline is buffered log writes plus a sync about once a second, and write-through replaces that with synchronous writes.

## The test

The first host was a Xeon E-2236 (6 cores, 12 threads, two enterprise NVMe drives in software RAID 0, clock pinned at 3.6 GHz), running the live server of a seeded XenForo forum. Each arm ran `mariadb-slap` with 64 clients and one million queries per load type, for three rounds in rotated order. Times are medians in seconds, so lower is better.

| Load | base | data write-through | log write-through | doublewrite=fast |
|---|---:|---:|---:|---:|
| inserts | 14.794 | 14.741 | 12.066 (-18.4 %) | 14.812 |
| updates | 20.178 | 20.118 | 16.316 (-19.1 %) | 20.133 |
| mixed | 11.952 | 11.869 | 11.731 (-1.8 %) | 11.926 |

All three rounds agreed within a few hundredths of a second. Write-through on the data files and `innodb_doublewrite=fast` changed nothing. Log write-through was the largest gain I have measured on this database.

## The second host

The script's rule is that nothing ships as a default unless it is faster, or at least no slower, on both Intel and AMD. The AMD host is an EPYC 7401P with two enterprise NVMe drives of the same generation, also in software RAID. Other people use it, so the test ran on a private MariaDB 11.8 instance in a temporary directory. That instance had its own socket and no network port, ran with the same settings, and was pinned to 12 cores the site doesn't use. Afterwards the instance and its directory were removed.

| Load | base | log write-through |
|---|---:|---:|
| inserts | 22.921 | 24.888 (+8.6 %) |
| updates | 26.797 | 27.188 (+1.5 %) |
| mixed | 18.483 | 19.823 (+7.2 %) |

Slower on every load.

## Why it differs

Both hosts' drives report a write-through cache to the kernel: they have power-loss protection, so a synchronous write doesn't have to wait for the flash. The difference is therefore not the drive class. It may be the CPU and its storage path, the RAID layout, or how a 12-core slice of a 48-thread host handles 64 clients. Two hosts are not enough to write a rule like "on when the disk has power-loss protection".

Durability is not the issue. Write-through makes each log write durable when it returns, so it is at least as safe as the buffered writes it replaces.

## Result

`innodb_log_file_write_through` stays off. It is one `SET GLOBAL` away if you want to measure it on your own hardware. Check the inserts and the mixed load: those are the ones that went in opposite directions here.
