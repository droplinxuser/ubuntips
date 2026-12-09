---
title: "Who compresses a logged-in XenForo page? Finding 12 % of PHP's CPU in zlib"
date: 2026-11-23T14:30:00+08:00
description: "A profile of XenForo member pages showed zlib using 12 % of PHP-FPM's CPU, because XenForo gzips its own pages at level 9. Moving compression to Angie made member pages 5-9 % faster. Along the way, a CPU turbo budget faked a 27 % speed-up."
tags: ["xenforo", "php-fpm", "angie", "nginx", "brotli", "gzip", "performance", "benchmark", "opcache", "turbo"]
---

Guest pages on my forums are handled. They come out of Angie's FastCGI cache at 125–135k requests per second on the 12-thread test box, and what's left of their cost is TLS. The pages that still cost real money are the ones nobody can cache, the ones for logged-in members. Every member view runs XenForo end to end, and on this hardware that meant about 260 thread pages per second.

So this cycle I looked for anything left on the logged-in path that the server, rather than the application, could make cheaper. My [provisioning script](/posts/one-idempotent-script/) already does the usual list: OPcache with the tracing JIT, one PHP-FPM worker per CPU thread, persistent database connections, sessions and cache in Valkey, MariaDB's thread pool. Guessing would just mean re-running old experiments, so I started with a profile.

## Where a member page spends its time

The setup is the same for every number below: a Xeon E-2236 (6 cores / 12 threads, 62 GB, NVMe RAID0), Ubuntu 26.04, PHP 8.5, Angie, MariaDB, Valkey, and XenForo 2.3.13 with 200 threads and 2,600 posts. Load comes from `wrk` over loopback TLS with 100 connections, logged in as a forum member. CPU mitigations were off for this cycle.

CPU per request for each service, from the cgroup counters during the member thread tier:

| Service | CPU per thread page | share |
|---|---:|---:|
| PHP-FPM | 36.9 ms | 92 % |
| MariaDB | 2.4 ms | 6 % |
| Angie (TLS + compression) | 0.28 ms | 0.7 % |
| Valkey | 0.22 ms | 0.5 % |

That's a PHP-bound page. Next I ran `perf record -a` during the same load and grouped it by library:

```
12.04%  php-fpm8.5   libz.so.1.3.1
 7.08%  php-fpm8.5   php-fpm8.5
 5.19%  php-fpm8.5   [JIT] tid 38507     (x12 workers, ~62 % together)
 4.91%  worker_thread mariadbd
 4.27%  php-fpm8.5   libc.so.6
```

zlib was 12 % of every sample on the machine, and all of it inside PHP. (The `[JIT] tid` lines are mostly the PHP interpreter itself, not JIT output. `opcache.huge_code_pages` copies the binary's code onto anonymous huge pages, and perf can't name it any more.)

## XenForo was compressing its own pages

XenForo gzips every page itself, at level 9, whenever the request's `Accept-Encoding` mentions gzip. One curl per header against a member page shows who did the work:

```
Accept-Encoding: gzip, br              -> content-encoding: gzip   (XenForo)
Accept-Encoding: br, gzip  (Cloudflare) -> content-encoding: gzip   (XenForo)
Accept-Encoding: br                    -> content-encoding: br     (Angie)
```

The annoying part is that I'd fixed this before. Three days ago I measured the split: guests keep XenForo's gzip, because the page cache stores that compressed body once and every hit reuses it, and members get plain HTML that the web server compresses. But I shipped that fix as a small block appended to each forum's `src/config.php`, and only `setup.sh --optimize` writes it. A forum installed after the server (the normal order) ran XenForo's level-9 gzip for every member until someone happened to run `--optimize`. This cycle's own test deployment was one of those.

The decision already lives in the web server, so the fix should too. The uncached XenForo handler now withholds the header from PHP:

```nginx
include snippets/fastcgi-php-noinfo.conf;
fastcgi_param HTTP_PROXY "";
fastcgi_param HTTP_ACCEPT_ENCODING "";
```

PHP sees no `Accept-Encoding` (a probe script printed `NULL`), sends plain HTML, and Angie compresses it with Brotli or gzip at level 4, outside the PHP pool. The cached-guest location still passes the cache key's encoding, so cache hits keep serving XenForo's stored gzip and nothing gets compressed twice. Both a fresh install and `--optimize` copy the configuration tree, so one changed file reaches new and running servers alike, and nothing in any forum directory gets edited.

## Before and after

Same host, same forum, old and new handler swapped inside each round with the order rotated, three rounds, all twelve tiers, CPU clock pinned (more on that below):

| Tier | before | after | change | p99 before → after |
|---|---:|---:|---:|---:|
| XenForo member, forum index | 473 req/s | 497 req/s | +5.1 % | 272 → 221 ms |
| XenForo member, thread page | 261 req/s | 285 req/s | +9.2 % | 566 → 503 ms |
| XenForo guest thread (cached) | 124,445 | 124,750 | +0.2 % | unchanged |
| WordPress member home | 118 | 118 | 0 % | unchanged |
| Chevereto member explore | 510 | 512 | +0.4 % | unchanged |

The spreads didn't overlap: the thread page ran 260–264 req/s before and 284–285 after. Per thread page, PHP went from 41.6 to 34.7 ms of CPU. Angie picked up about 2 ms for Brotli, so the whole server still does 10 % less work per page (45.5 → 40.8 ms). Brotli at level 4 costs a fraction of level-9 gzip, and it runs in Angie's event loop instead of tying up one of only twelve PHP workers. The bytes hardly changed: 17.6 KB from XenForo's gzip 9, 17.1 KB from Angie's Brotli 4.

## The clock that lied

Halfway through, the numbers jumped. After a PHP-FPM restart the member tiers read 594 and 361 req/s, against 510 and 285 just before, with no configuration change. I spent an hour on a "long-lived worker" theory (JIT buffer exhaustion, heap fragmentation, persistent connections). The JIT buffer was fine, since XenForo uses under 1 MB of the 64 MB, and a mixed WordPress/Chevereto load didn't slow XenForo down.

Then I printed the CPU clock next to each run:

| Run | req/s | mean clock | PHP ms per page |
|---|---:|---:|---:|
| steady | 350 | 4.5 GHz | 27.4 |
| steady | 347 | 4.5 GHz | 27.5 |
| next | 326 | 4.1 GHz | 30.0 |
| after a PHP reload | 332 | 4.1 GHz | 29.4 |

PHP's CPU per request follows the clock exactly: 4.5 / 4.1 = 1.10 = 30.0 / 27.4. This CPU's turbo is limited by power, not temperature. It may draw 112 W for a while (PL2), then has to drop to 80 W (PL1), which means 4.1 GHz with all cores busy and lower still after a heavy run. The thermal throttle counters were zero and the package sat at 35 °C. My "restart effect" was really the previous test leaving the box idle, which refilled the turbo budget for whatever ran next. It also explains why, two cycles ago, whichever variant ran first in a block always looked 16–24 % better.

The fix is dull: pin the ceiling below the sustained all-core clock while benchmarking.

```bash
for f in /sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq; do
  echo 3600000 > "$f"
done
```

At 3.6 GHz, two back-to-back runs read 285 and 286. The test harness now does this (`set-clock.sh`), and every benchmark row prints the mean clock beside the result. On a box that turbos, an unpinned benchmark ends up measuring GHz rather than your config change.

## Three ideas that didn't make it

- PHP's heap on transparent huge pages (`USE_ZEND_ALLOC_HUGE_PAGES=1`). The host already runs THP in `madvise` mode, so only PHP's request heap would get 2 MB pages. A single request worked. Under 100 connections the pool stopped answering: 0–5 req/s and 60 timeouts, in all three rounds. Not shipped, and written down here so nobody tries it again.
- More PHP-FPM workers. 12, 15 and 18 workers on 12 threads gave 580 / 577 / 580 req/s on the index, all within noise. One worker per thread stays.
- A lower Brotli level for dynamic HTML. Level 1 is +4–6 % on member pages but sends 40 % more bytes to every direct visitor (23.9 KB vs 17.1 KB). Levels 2 and 3 were inside the noise. The default stays at 4. The README now lists the trade-off, and an origin whose only client is Cloudflare can pick 1.

## Checks

A fresh install took 2:36 with 0 warnings: 1,496 unit checks, 227 dry runs, 67/67 security probes, 86/86 guest-cache cookie cases, and 0 unexpected results in the functional suite. There are two new regression checks. One asserts that the handler withholds the header (and that the cached location doesn't). The other requests a member page with `br, gzip` and requires Brotli back, which only Angie produces. `--optimize` on a server with the old handler rolled the change out, and a second `--optimize` changed 0 of 3,034 recorded settings. The test host went back to its pristine 696-package manifest with 0 changed files under `/etc`. My first restore attempt left behind the 8 GB swap file that `--purge` keeps on purpose, so the restore tool now removes it.

## Notes for next time

Profile by library before tuning anything. "PHP is slow" was true and useless; "12 % of the box is zlib inside PHP" took one `perf report --sort dso` to find and one line to fix.

If the web server can make a decision, make it there. A fix stored in application files misses every application installed after the setup run.

And print the clock beside every benchmark. On a turbo CPU, an idle gap between two runs is a configuration change you didn't make.
