---
title: "Two more InnoDB write settings on NVMe"
date: 2026-12-10T05:15:00+08:00
description: "A 4 KB redo-log write-ahead made inserts 2.5 % faster on a Xeon with NVMe drives. Earlier pre-flushing of dirty pages did nothing. Neither is a default yet."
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

## Not a default yet

My rule for defaults is that a change has to hold up on AMD as well as Intel. Redo-log settings are exactly where the two have disagreed before: unbuffered log writes were 18 % faster on this Xeon and 8.6 % slower on an AMD EPYC with the same class of drive. The only AMD machine I have right now is a shared development server. Its MariaDB package is confined by AppArmor to its own data directory, so a private test instance would mean changing its security profile, and I won't do that on a machine other people use.

The write-ahead setting stays at the drive's block size until I can measure it on AMD. Pre-flushing stays off.
