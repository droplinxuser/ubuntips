---
title: "Eleven ways to run PHP, and why I'm keeping PHP-FPM"
date: 2026-11-23T07:30:00+08:00
description: "I ran eleven PHP runtimes on one application-shaped workload, then put WordPress, XenForo and Chevereto on the ones that can run them unmodified. Worker runtimes are 1.4-1.6x faster, but only after porting the application, so PHP-FPM stays the default."
tags: ["php", "php-fpm", "frankenphp", "roadrunner", "swoole", "openswoole", "workerman", "reactphp", "amphp", "opcache", "benchmark", "xenforo", "wordpress", "chevereto"]
---

The [last cycle](/posts/which-web-server-for-a-php-origin/) compared six web servers in front of the same PHP-FPM pool. The server core turned out to be noise: every nginx-family build landed inside the run-to-run spread, and the 100x factor was the generic page cache. So the next thing to check was whether the way PHP itself runs makes a difference.

PHP-FPM is the default in my [provisioning script](/posts/one-idempotent-script/). The alternatives make big claims. FrankenPHP embeds PHP in a Go server. RoadRunner and Swoole keep the application in memory between requests. Workerman, ReactPHP and AMPHP turn PHP into an event loop. PHP-CGI is the old baseline everybody moved away from. This cycle put all of them on the same workload, and then ran the three applications on the ones that can run them unmodified.

I'm keeping PHP-FPM. For WordPress, XenForo and Chevereto, request time goes to the database and the template, and the SAPI barely matters. The persistent-worker runtimes really are 1.4-1.6x faster, but getting that means porting the application, not swapping the server.

## Two test beds

A server that runs the application unmodified and one that needs a rewritten front controller can't be compared in a single benchmark, so I used two layers.

**Layer 1, the real applications.** PHP-FPM 8.5, PHP-CGI 8.5 and FrankenPHP 1.14 (which embeds PHP 8.6) served the actual WordPress, XenForo and Chevereto document roots over TLS on `:443`, one server at a time, with no page cache, since a cache would hide the PHP path I was measuring. Same database, same Valkey, same files, 100 connections, 8 seconds, three rounds, order reversed on even rounds. Member tiers used real session cookies.

**Layer 2, the runtime ceiling.** A shared application-shaped workload: a 60-file framework bootstrap, two MariaDB statements, one Valkey `GET`, a 13 KB template with 160 rows, a SHA-256 of the page and a JSON round-trip. PHP-FPM, PHP-CGI, FrankenPHP classic, FrankenPHP worker, RoadRunner 3.0, Swoole 6.2, OpenSwoole, Workerman 5.2, ReactPHP 1.12, AMPHP 3.4 and PHP's built-in server each got 12 workers (for ReactPHP and AMPHP, twelve event-loop processes sharing the port), the same OPcache and tracing JIT (`opcache.jit=tracing`, 64 MB), the same Angie in front, gzip off, `wrk -t4 -c64 -d8s`, 3 rounds. CPU is each backend's cgroup usage divided by the requests completed; Angie's CPU is reported separately.

I left OpenLiteSpeed out for the same two reasons as last cycle. Its LSCache module only stores responses that an application plugin marks, and Chevereto and XenForo have no such plugin. And its fast path is LSAPI, a different PHP SAPI, so measuring it against PHP-FPM would compare two PHP builds rather than two servers.

The host is the same disposable 6-core/12-thread Xeon E-2236 with 62 GB RAM and NVMe RAID0, mitigations off, restored to its pristine package manifest afterwards.

## Layer 2: the same work on every runtime

| Runtime | req/s (median) | spread | p50 | p99 | PHP CPU ms/req | RSS |
|---|---:|---:|---:|---:|---:|---:|
| Workerman 5.2 | 13,872 | 3.3% | 4.57 ms | 5.72 ms | 0.373 | 420 MB |
| Swoole 6.2 | **14,034** | 4.4% | 4.26 ms | 14.48 ms | 0.370 | 437 MB |
| OpenSwoole | 13,310 | 4.6% | 4.97 ms | 7.82 ms | 0.430 | 403 MB |
| FrankenPHP worker | 9,620 | 13.8% | 6.57 ms | **8.34 ms** | 0.653 | 152 MB |
| PHP built-in server | 9,294 | 4.7% | 6.80 ms | 8.79 ms | 0.608 | 382 MB |
| PHP-CGI 8.5 | 9,215 | 14.2% | 6.84 ms | 8.79 ms | 0.620 | 319 MB |
| PHP-FPM 8.5 (baseline) | 8,884 | 15.9% | 7.14 ms | 8.91 ms | 0.604 | 281 MB |
| RoadRunner 3.0 | 7,917 | 0.7% | 7.98 ms | 9.75 ms | 0.899 | 910 MB |
| FrankenPHP classic | 7,633 | 13.6% | 8.15 ms | 13.33 ms | 0.918 | 207 MB |
| AMPHP 3.4 | 6,505 | 2.1% | 8.90 ms | 33.59 ms | 0.971 | 936 MB |
| ReactPHP 1.12 | 2,165 | 11.1% | 27.85 ms | 33.82 ms | 0.279 | 72 MB |

The bootstrap isn't where the time goes. With OPcache the 60-file include costs about 0.05 ms, and the two queries and the render dominate. That's why PHP-FPM, which pays for the bootstrap on every request, lands in the same band as FrankenPHP worker, which boots once. Worker mode does help, but only measurably inside FrankenPHP: classic 7.6k → worker 9.6k req/s (+26%), and p99 13.3 → 8.3 ms (-38%).

What surrounds the worker matters more than the worker. RoadRunner (0.90 ms of CPU per request) and AMPHP (0.97) spend as much on PSR-7 request objects, Goridge IPC or the event loop as the bootstrap saves. Workerman and Swoole skip that layer and roughly halve the CPU: 0.37-0.43 ms per request against 0.60 for FPM. ReactPHP has the lowest CPU per request of all (0.28 ms) and the worst throughput at 100 connections (2.2k req/s, 27.9 ms p50). One event loop per process is efficient, but it doesn't scale for this kind of concurrency.

PHP-CGI isn't slower than FPM here; it's inside the spread. It does use far more memory in the real-app layer, because it has no shared pool manager, and there's no production reason to move to it.

## Layer 1: the applications I actually run

No page cache, 100 connections, medians of three rounds. Every row had `0` non-2xx responses.

| Server | WP post | XF thread | Chevereto home | WP member | XF member | PHP CPU (WP/XF/Chev) |
|---|---:|---:|---:|---:|---:|---:|
| PHP-FPM | 143 | 324 | **1,482** | 137 | **271** | 69.6 / 30.8 / 5.4 ms |
| PHP-CGI | **154** | **348** | 1,674 | **148** | 283 | 69.0 / 31.5 / 5.2 ms |
| FrankenPHP | **157** | 341 | 830 | 143 | 254 | 69.4 / 32.6 / 11.2 ms |

WordPress and XenForo are bound by the application. A WordPress post renders at 143-157 req/s and a XenForo thread at 324-348 req/s across three completely different execution models, and the difference between servers is smaller than some servers' own round-to-round spread. FrankenPHP keeps up there, then loses 44% on Chevereto (830 vs 1,482 req/s, 11.2 ms of PHP CPU against 5.4). There were no redirects and no errors; it just has a heavier request path for that application.

Vendor benchmark tables don't show this part. Changing the server doesn't make the page cheaper to build. Two database statements, a 13 KB render and a 5 ms CPU budget per request cost the same whichever server runs them.

## What I'd recommend

- **Keep PHP-FPM.** It's the fastest, or within noise of the fastest, on every application tier. It has a pool manager, a slow log and graceful reloads, and the lowest memory of the FastCGI options. Nothing here justifies replacing it.
- **Swoole/OpenSwoole or Workerman only as part of an application project.** They're where the real 1.4-1.6x is, and they need every PHP file to be safe in a long-lived process: static state, leaked request data, sessions, `$_ENV` not being reset. WordPress, XenForo and Chevereto aren't written for that. You'd need a worker-safe front controller and a compatibility pass, and XenForo would need an add-on.
- **FrankenPHP works as a server but isn't faster.** Worker mode is a real improvement over its own classic mode, and it uses the least memory of the FastCGI-style group (152 MB). It doesn't beat FPM on this workload, though, and it regresses Chevereto. Its embedded PHP 8.6 is convenient, but it's one more thing to track.
- **RoadRunner and AMPHP are slower than FPM** on this workload. ReactPHP is efficient per request and a poor fit for 100 connections.
- **For a big PHP win, look at caching and queries.** The same host does 115k-144k req/s on cached guest pages against 143-1,674 on uncached ones. Switching PHP server changes things by less than 10%.

## A cache leak found in the same run

The cycle's other change started as an audit item and turned out to be a real leak. The guest caches bypassed on a fixed list of session cookie names and treated every other cookie as having no effect on the page. A plugin session or an SSO token outside that list could produce a personalised page that then got stored and served to every guest.

The caches now deny by default. One `map` with one PCRE pass per request (and no regex at all when there's no Cookie header) accepts only analytics and consent cookies, CDN and bot-management cookies, and the applications' own guest cookies that don't change the page. Anything unknown is rendered by PHP and never stored. A language selector still bypasses the cache, because it changes the page and isn't part of the cache key yet.

The end-to-end Anubis run caught something the source tests couldn't. Anubis sets `techaro.lol-anubis-auth-*` on every visitor, and the first version of the rule treated it as unknown, so every single request on an Anubis-fronted host became a cache bypass. With the pass cookie on the allowlist the same request is a cache hit, and Anubis costs 0.0008 ms of CPU per request.

That's why I keep running the audit on a disposable host. The unit tests knew the rule and the cookie suite knew the applications, but it took a request through the real proxy chain to find the cookie the proxy itself sets.

## Everything that was measured

- 11 runtimes on one application-shaped workload, 3 rounds each.
- 3 servers on 3 real applications, 5 tiers, 3 rounds, no page cache.
- 1,612 unit checks, 227 dry runs, 67 security probes, 86 guest-cache cookie cases, 0 unexpected responses from the functional suite.
- One install + two `--optimize` runs: 3,076 configuration facts, zero differences.
- Restored to the same 696-package manifest afterwards.

The harness is in the repository: `tests/stress-site/php-server-shootout.sh` and `tests/stress-site/php-appsim/`. The full method and every row are in the cycle's `AUDIT-20261123-1.21.61.md`, linked from the repository. The numbers will age, but you can rerun the method yourself.
