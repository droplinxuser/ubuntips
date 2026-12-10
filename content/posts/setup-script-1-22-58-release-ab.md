---
title: "Setup script 1.22.58: 3-4 % faster uncached pages and tighter caching rules"
date: 2026-12-10T05:20:00+08:00
description: "1.22.58 raises PHP's JIT trace limits, keeps WordPress login and cron responses out of the guest cache, sandboxes SVG files on every site and stops caching Flarum's auto-login page. Uncached XenForo pages are 3-4.5 % faster."
tags: ["nginx", "php", "xenforo", "wordpress", "flarum", "security", "benchmark"]
---

My setup script's 1.22.58 (nginx tree 1.7.16) has one performance change and a handful of security fixes. This post compares the whole release against 1.22.57 on the same machine.

## What changed

* **PHP's tracing JIT gets more room.** Hosts with three or more CPUs now get 8192 root traces instead of PHP's 1024. [The JIT post](/posts/php-jit-trace-limits-xenforo/) explains why.
* **WordPress: only `index.php` uses the guest cache.** nginx's cache was switched on for the whole server, so it also applied in the location that runs every other PHP file. A guest response from `wp-login.php`, `wp-cron.php` or a plugin's PHP endpoint could be stored and replayed to the next visitor.
* **SVG files get the sandbox policy on every site.** An SVG can carry JavaScript. The `Content-Security-Policy: ... sandbox` header that stops it from running was only set on XenForo's and Chevereto's asset locations. It's now part of every server's header set, so WordPress and Flarum uploads get it too.
* **Flarum: a page that logs someone in through the remember-me cookie is never cached.**
* **Private keys keep mode 600, and the default certificate no longer names the server.** Its subject is now `CN=origin`, and an older one that carried the hostname is replaced in place.

## Old release against new

Xeon E-2236, clock pinned at 3.6 GHz, PHP 8.5 with PGO and BOLT, loopback `wrk` with 100 connections for 10 s per tier, three rounds in rotated order. The old arm ran 1.22.57's nginx tree with PHP's trace limits, and the new arm ran 1.22.58's tree with the raised limits. Median req/s with the range across rounds, and p99:

| Tier | 1.22.57 | 1.22.58 |
|---|---:|---:|
| guest home (cached) | 145,771 [144,857-146,664], 0.79 ms | 144,105 (-1.1 %) [143,907-144,287], 0.78 ms |
| guest thread (cached) | 109,082 [108,257-109,275], 1.20 ms | 111,475 (+2.2 %) [110,110-111,511], 1.01 ms |
| guest home (uncached) | 398 [394-407], 311 ms | 416 (+4.5 %) [413-416], 282 ms |
| guest thread (uncached) | 400 [400-401], 324 ms | 413 (+3.2 %) [412-417], 317 ms |
| member home | 358 [354-359], 369 ms | 371 (+3.6 %) [371-375], 346 ms |
| member thread | 307 [306-308], 439 ms | 320 (+4.2 %) [318-321], 409 ms |

Every uncached tier is faster, with ranges that don't overlap, and PHP-FPM used 3-5 % less CPU per page. The cached home page came out 1.1 % lower with the same p99, which is inside this tier's usual 3 % spread. The cached thread page went the other way.

## Anubis gate

With the optional [Anubis](/posts/anubis-gate-cached-pages-five-rounds/) gate switched on, five rounds:

| Tier | 1.22.57 | 1.22.58 |
|---|---:|---:|
| cached page | 37,785 | 38,001 |
| uncached page | 431 | 435 |
| visitor with a pass | 433 | 435 |

The gate itself didn't change, and its numbers didn't either. Uncached pages behind Anubis run at about 435 req/s in both releases. This benchmark asks for uncompressed pages (no `Accept-Encoding`), so its numbers don't compare directly with the table above.

## Database

`mariadb-slap` came out the same as before: 14.3 s for inserts, 20.2 s for updates, 12.0 s mixed and 5.7 s for key reads. No MariaDB setting changed. The one that looked promising [passed its AMD test later the same day](/posts/mariadb-log-write-ahead-and-dirty-page-lwm/) and is a default since 1.22.59.
