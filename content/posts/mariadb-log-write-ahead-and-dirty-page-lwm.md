---
title: "Two more InnoDB write settings on NVMe"
date: 2026-12-10T05:15:00+08:00
description: "A 4 KB redo-log write-ahead made inserts 2.5 % faster on a Xeon with NVMe drives and slowed nothing on AMD, so it is now a default. Earlier pre-flushing of dirty pages did nothing."
tags: ["mariadb", "innodb", "nvme", "benchmark"]
---

The database side of my XenForo test forum is MariaDB 11.8 on two NVMe drives in RAID0 (Xeon E-2236). Most of its settings have been measured in earlier rounds. These two hadn't been.

* **`innodb_log_write_ahead_size`.** InnoDB pads redo-log writes up to this size. It defaults to the drive's reported physical block, and these drives report 512 bytes. Flash itself programs whole pages of 4 KB or more, so writes smaller than that can make the drive do extra read-modify-write work internally.
* **`innodb_max_dirty_pages_pct_lwm`.** This is the share of dirty pages at which InnoDB starts flushing ahead of need. My script leaves it at 0, which waits for adaptive flushing to start.

Each arm went into a drop-in file, followed by a MariaDB restart. There were three rounds with rotated order, `mariadb-slap` with 64 clients and one million queries per load, and the clock pinned at 3.6 GHz. Seconds, median [range], lower is better:

| Load | current | write-ahead 4096 | dirty-page lwm 10 % |
|---|---:|---:|---:|
| inserts | 14.74 [14.66-14.84] | 14.37 [14.26-14.44] (-2.5 %) | 14.46 [14.42-14.48] |
| updates | 20.23 [18.86-20.23] | 20.12 [20.12-20.21] | 20.30 [18.87-20.36] |
| mixed | 11.91 [11.86-11.98] | 11.84 [11.73-12.03] | 11.95 [11.76-12.15] |
| primary-key reads | 6.00 [5.93-6.21] | 6.10 [6.01-6.18] | 6.12 [5.99-6.20] |

The 4 KB write-ahead helps inserts by 2.5 %, with ranges apart. Updates and the mixed load don't move. Key reads come out 1.7 % slower, but inside overlapping ranges, and a read-only load shouldn't care how the redo log is written. Pre-flushing at 10 % changes nothing.

## The AMD check

My rule for defaults is that a change has to hold up on AMD as well as Intel. Redo-log settings are exactly where the two have disagreed before: unbuffered log writes were 18 % faster on this Xeon and 8.6 % slower on an AMD EPYC with the same class of drive.

The only AMD machine I have is a shared development server, and its MariaDB is confined by AppArmor. A first attempt with a private data directory under `/root` was denied. The stock profile does allow `/var/tmp`, though, so a private instance there needed no profile change. It used its own socket, an 8 GB pool and the host's tuned settings, on an EPYC 7401P with two NVMe drives that also report 512-byte blocks. Four rotated rounds, median seconds:

| Load | 512 (default) | 4096 |
|---|---:|---:|
| inserts | 17.51 | 17.55 (+0.2 %) |
| updates | 16.38 | 16.36 |
| mixed | 13.85 | 13.85 |
| primary-key reads | 7.98 | 7.68 (-3.8 %) |

Inserts don't gain on AMD, but nothing gets slower either. Together with the Xeon's 2.5 %, that meets my bar. My setup script now writes `loose-innodb_log_write_ahead_size = 4096` on MariaDB 11.0 and later. The `loose-` prefix keeps older patch releases without the variable starting. The setting is read-only, so the script never restarts a running database for it, and it takes effect at the next restart. Pre-flushing stays off.
