---
title: "The MariaDB query cache earned its place back, and 14,000 lines of migration code left"
date: 2026-11-30T21:50:00+08:00
description: "With every server on 1.22, my setup script dropped about 14,200 lines of one-time migration code behind a guard that refuses hosts still in the old state. Of nine performance ideas tested in the same cycle, only the MariaDB query cache won, making uncached XenForo pages 9-11 % faster."
tags: ["mariadb", "xenforo", "php", "benchmark", "maintenance"]
---

For the last two weeks [my setup script](/posts/nginx-from-source-and-no-packages/) carried a one-time migration: the code that moved a 1.21 server from Angie to a compiled nginx, from Sury's PHP packages to a source build, and from a packaged Redis or Valkey to the compiled Valkey ([how that went](/posts/migrating-sury-php-hosts-to-source-builds/)). Every server I run has been through it now. This cycle removed it, and I used the same test runs to look for more speed in nginx, PHP, Valkey, MariaDB and Elasticsearch.

## Deleting code that live servers might still need

Migration code is easy to write and hard to delete. The day it goes, any server that didn't finish the migration is stuck with a script that no longer understands it. So I removed it in two steps.

### A guard first

Before any mode runs, setup.sh now checks for a 1.21 state: an unfinished migration record, the temporary `policy-rc.d` the migration installs, a 1.21 build trigger, Angie still serving, or a packaged PHP-FPM, Valkey or Redis still serving on a host that shows signs of 1.21 (Sury packages, an Angie directory) and never started the migration. Any of these stops the run with one message: check out v1.22.35, the last release with the migration, and run `--optimize` with it. `--purge` and `--diagnostics` still run on such a host.

My first draft of the guard was wrong in two ways, and an independent review caught both. It refused hosts that had finished the migration with a package still serving on purpose (the migration leaves a small host below the 4 GB class on its packaged Redis). And its warning about packages left installed but stopped suggested `apt-get purge`, which on these hosts deletes configuration and data directories the source builds still read. A cleanup hint in a refusal message is a command someone will copy, so it had to go.

A final review before the release caught a third problem. Every setup.sh run creates its state directory, so from its second run on, the draft would also have refused a host that was never on 1.21 but happened to run Ubuntu's own php-fpm. The guard now asks for evidence of 1.21, not just for a package.

### Then a read-only check of every server

Part of the old code wasn't the migration itself but cleanup for leftovers it might have left behind: an Anubis bot-filter unit, Angie's ACME client stanza, a Brotli/zstd `load_module` line, a PHP `update-alternatives` group, a Sury diversion of `/usr/bin/php`, an old allocator recorded in a PHP build. Each of those cleanups can only go once no server has the leftover. Rather than guess, I ran a script on all 22 servers, as root but writing nothing, that called the new guard's own function plus one check per leftover.

Every server passed the guard. Eight of the ten leftover checks were clean everywhere, so that code went. Two weren't: seven migrated servers never recorded that a PHP extension cleanup had finished, and two still carry a list of extensions to drop. Those two helpers stay for another release. The check also turned up one server that had only ever had a 1.20 `--basic` run and one that setup.sh never managed at all. Both are worth knowing about before I point a new release at them.

In total about 14,200 lines left the repository and 2,300 came in, mostly the guard, its tests and the query cache work below. To show nothing else changed I ran a parity test on the test box: a fresh install of the new code against a fresh install of 1.22.35, and `--optimize` with the new code on a 1.22.35 server. Both compared `/etc`, the systemd units, `nginx -T`, `php -i`, the PHP-FPM pools, every Valkey setting, every MariaDB variable, sysctl and the crontab. The only differences were the query cache, a timestamp Elasticsearch's package writes into its own configuration, and counters.

## Nine ideas, one winner

The test box is a Xeon E-2236 (6 cores, 12 threads, 62 GB, NVMe RAID0) on Ubuntu 26.04 with a XenForo 2.3.13 forum seeded with 20,000 members, 10,000 threads and 100,000 posts. PHP 8.5 is built from source, MariaDB is 11.8, sessions and cache are in Valkey and search is on Elasticsearch. Every idea ran as an interleaved A/B, with the two arms alternating inside each round, six rounds, and the CPU clock pinned at 3.6 GHz so turbo can't reward whichever arm runs after an idle gap. The bar for a new default is the usual one: at least 2 % faster on some page type and slower on none.

| Idea | Uncached and member pages | Verdict |
|---|---|---|
| MariaDB query cache, 64 MB | **+9.6 to +11.2 %** | new default |
| ...with a writer posting 2 replies a second | +9.2 to +11.9 % | holds |
| ...with 48 PHP workers, 200 connections and the writer | +7.5 to +10.3 % | holds |
| InnoDB adaptive hash index on | +0.3 to +0.6 % | under the bar |
| jemalloc for MariaDB (on top of the query cache) | 0.0 to +0.3 % | nothing |
| multi-size transparent huge pages (`always`) | +0.5 to +0.7 % | under the bar |
| PHP-FPM workers on `SCHED_BATCH` | -0.3 to +0.7 % | noise |
| PHP garbage collector off (`zend.enable_gc=0`) | -0.3 to -0.9 % | slower |
| MariaDB one-thread-per-connection instead of the thread pool | -2.5 to -5.2 % | slower |

### Why the query cache works on this forum

The query cache has a bad reputation, and mostly it earned it: one global lock, and every write to a table throws away every cached result that read it. MySQL removed it in 8.0. MariaDB kept it, and my setup script had it switched off since long before 1.22.

I expected it to lose. On this forum it comes out well ahead, and you can see why by looking at the cache itself. XenForo asks the same small set of questions on every page: options, style and phrase lookups, permission caches, node lists, the online-user count. About 35 distinct queries end up cached, in less than 1 MB, and they're hit about 245,000 times per benchmark round. The tables behind them rarely change. Posting a reply writes to the post, thread and user tables, which drops the few cached results that read them and leaves the rest alone.

That's why the gain held up in the two tests meant to break it. With a background writer posting two replies a second (1,859 posts during the run) it stayed at 9-12 %. With the PHP workers quadrupled to 48 and 200 concurrent connections, to put pressure on the global lock, it was still 7.5-10 %.

The size comes from RAM rather than a fixed 64 MB: RAM/1024, rounded down to 8 MB steps and kept between 16 and 64 MB, which is 56 MB on this box. A bigger cache only makes invalidation slower. `--optimize` switches it on with `SET GLOBAL`, so MariaDB doesn't need a restart. `SETUP_MARIADB_QUERY_CACHE=0` keeps it off for workloads where it doesn't fit, like a write-heavy site that keeps a few hot tables changing.

### 1.22.35 against 1.22.36

Same box, same forum data, median of five rounds:

| Page | 1.22.35 | 1.22.36 | p99 latency |
|---|---:|---:|---|
| guest home, cached by nginx | 116,271 req/s | 115,673 (noise) | 1.02 -> 1.00 ms |
| guest home, uncached | 368 | 407 (+10.6 %) | 344 -> 326 ms |
| guest thread, uncached | 385 | 419 (+8.8 %) | 352 -> 298 ms |
| member home | 329 | 364 (+10.6 %) | 410 -> 380 ms |
| member thread | 298 | 325 (+9.1 %) | 471 -> 400 ms |

The cached guest page never reaches PHP or MariaDB, so it doesn't move. Everything PHP renders got about a tenth faster, and the slowest requests improved the most.

### The ideas that lost

- One thread per connection gave back everything the thread pool had already won. With PHP holding a persistent connection per worker, the pool keeps the number of threads running inside InnoDB near the core count.
- The adaptive hash index helps repeated lookups into hot B-tree pages. Here the buffer pool already holds the whole forum and the query cache now answers the most repeated reads, which most likely left it little to do.
- Turning off PHP's garbage collector was slightly slower. My guess is that XenForo builds few reference cycles per request, so the collector rarely runs anyway and switching it off saves nothing you can measure.
- `SCHED_BATCH` and multi-size huge pages measured inside the noise. Both are cheap to apply, which is exactly why they need the 2 % bar: a default that changes nothing still costs a line of code and a line in every report.

## What this doesn't prove

All of it ran on one Intel box; the AMD test machine is gone. Most of my database servers run MariaDB 10.11 (Ubuntu 24.04), and the gain was measured on 11.8. The query cache code is old and stable in both, so I expect the gain to carry over, but I haven't measured it there.

What I could check is the switch itself. **Update:** the first live server to get the release runs MariaDB 10.11.14 and started with the cache off. `--optimize` switched it on with `SET GLOBAL` (OFF to 56 MB) in a 21-second run, with the same MariaDB process before and after and no service restarted. A probe of the site saw only 200s, and a minute later the cache had served its first 215 hits. If a server ever refuses the change, the value just waits for its next restart. `--optimize` never forces that restart; it retries the live switch on every run and says in its report when the cache is configured but still off on the running server.
