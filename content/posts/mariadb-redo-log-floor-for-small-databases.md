---
title: "A small MariaDB database still wants a 256 MB redo log"
date: 2026-12-08T14:30:00+08:00
description: "My setup script sized MariaDB's redo log at a quarter of the buffer pool, which gave a 176 MB forum database a 64 MB log. With mariadb-slap on the Xeon test host, 256 MB was 2-4 % faster on writes and updates, and 1 GB added nothing."
tags: ["mariadb", "innodb", "performance", "benchmark"]
---

InnoDB writes every change to its redo log before it touches the data pages, then flushes the changed pages in the background. When the log is nearly full it has to flush pages early to free space, which is called a checkpoint. My setup script sizes the redo log at a quarter of the buffer pool, as mysqltuner recommends. It also sizes the pool to the data plus 5 %, so the pool doesn't hold memory the data doesn't use. On a small database those two rules multiply. The 176 MB forum on the test host got a 128 MB pool and a 64 MB redo log, and seeding that forum pushed 687 MB of redo through the 64 MB log, so it checkpointed over and over.

## Three log sizes

MariaDB 11.8 can resize the redo log while it runs, so each arm was a single `SET GLOBAL innodb_log_file_size` with no restart. I ran it on the Xeon E-2236 test host (6 cores, 12 threads, two NVMe drives, clock pinned at 3.6 GHz), with `innodb_flush_log_at_trx_commit = 2` as the script sets it. Each arm ran `mariadb-slap` with 64 clients and one million queries of each load type, three rounds in rotated order. Times are in seconds, lower is better.

| Load | 64 MB | 256 MB | 1 GB |
|---|---:|---:|---:|
| inserts | 15.054 | 14.516 (-3.6 %) | 14.494 |
| updates | 23.588 | 22.953 (-2.7 %) | 22.810 |
| mixed | 12.161 | 11.937 (-1.8 %) | 11.885 |

Going from 64 MB to 256 MB removes most of the checkpoint pressure. Going on to 1 GB removes almost nothing more. You can see the early flushing as extra IO: in the first round the update load wrote 137 MB of data pages with the 64 MB log, 85 MB with 256 MB and 12 MB with 1 GB.

Here the redo log costs disk space and nothing else. The script writes it with O_DIRECT, so it doesn't sit in the page cache, and crash recovery only reads the part of the log written since the last checkpoint.

## What changed in 1.22.52

Release 1.22.52 gives every server a redo log of at least 256 MB, unless the data directory has less than 4 GB free. The same release caps it at 4 GB. A 47 GB pool used to get an 11.7 GB log, which only made crash recovery longer. MariaDB 10.6 can't resize the log while running, so there the new size takes effect at the next restart; the script doesn't restart the database itself.

I only measured this on Intel.
