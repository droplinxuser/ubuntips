---
title: "Setup script 1.22.60: faster TLS handshakes and a PHP fix for AMD"
date: 2026-12-10T18:15:00+08:00
description: "1.22.60 switches origin certificates to ECDSA, turns on TLS session tickets, makes opcache.huge_code_pages work again and merges duplicate nginx maps. Cached pages on AMD are 4.5-6.3 % faster; the Xeon is unchanged."
tags: ["nginx", "php", "xenforo", "anubis", "security", "benchmark"]
---

My setup script's 1.22.60 (nginx tree 1.7.17) is mostly about TLS and PHP's build, plus a round of nginx cleanup and security fixes. This post compares it with 1.22.59 on the same machines.

## What changed

* **ECDSA P-256 origin certificates and TLS session tickets.** 25 % to twice as many handshakes per second. [The certificate post](/posts/origin-certificates-ecdsa-and-session-tickets/) has the numbers.
* **opcache.huge_code_pages works again** in profile-guided PHP builds: +3-4.7 % on AMD. [The PHP post](/posts/php-huge-code-pages-silently-compiled-out/) explains what broke.
* **nginx maps and `if` blocks merged.** Several maps computed the same thing from the same input; they are now one map each, and duplicate `if` conditions were merged.
* **IPv6 loopback (`::1`) is treated like `127.0.0.1`** when nginx decides whether a request arrived over HTTPS.
* **Security and robustness fixes** found in the audit, each with a test.

## nginx tree, old against new

XenForo 2.3 on PHP 8.5 (PGO), loopback `wrk`, three rounds in rotated order, only the nginx tree changed. Median req/s with the range, and p99:

| Tier | Xeon 1.22.59 | Xeon 1.22.60 | AMD 1.22.59 | AMD 1.22.60 |
|---|---:|---:|---:|---:|
| guest home (cached) | 144,897 [142,127-146,573], 0.91 ms | 144,598 (-0.2 %), 0.95 ms | 51,552, 2.45 ms | 54,821 (+6.3 %), 2.33 ms |
| guest thread (cached) | 104,780 [103,905-106,516], 1.18 ms | 105,362 (+0.6 %), 1.30 ms | 41,032, 2.91 ms | 42,873 (+4.5 %), 2.82 ms |
| guest home (uncached) | 423 [420-426], 306 ms | 420 (-0.7 %), 290 ms | | |
| guest thread (uncached) | 320 [319-321], 441 ms | 319 (-0.3 %), 435 ms | | |
| member home | 376 [373-376], 297 ms | 374 (-0.5 %), 362 ms | 267.9, 97.8 ms | 268.1 (+0.1 %), 97.2 ms |
| member thread | 247 [246-248], 610 ms | 248 (+0.4 %), 575 ms | | |

The Xeon E-2236 (clock pinned at 3.6 GHz) is unchanged within noise, and PHP-FPM's CPU time per page didn't move. On the AMD EPYC 7401P both cached tiers gained, with ranges that don't overlap. My guess is that fewer map evaluations per request matter more on its slower cores.

## Anubis gate

With the [Anubis gate](/posts/anubis-back-for-uncached-php-pages-only/), Xeon, three rounds, req/s:

| Tier | gate off | gate on |
|---|---:|---:|
| cached page | 38,191 -> 40,208 | 38,679 -> 39,036 |
| uncached page | 447 -> 441 | 449 -> 445 |
| visitor with a pass | 446 -> 445 | 441 -> 444 |

All within noise. The gated uncached tiers are bound by PHP, like the guest tiers above. (No `Accept-Encoding` here, so these don't compare with the first table.)

## Tried and not adopted

* **16 PHP-FPM workers instead of 12** on the Xeon: 0 to -1.9 %.
* **More aggressive JIT thresholds:** 0 to +1.2 %, under the 2 % bar.
* **MariaDB's 1 GB redo log and adaptive hash index:** [no gain, and slower updates](/posts/mariadb-1g-redo-and-adaptive-hash-recheck/).

## Compatibility

XenForo 2.3.14 runs cleanly on PHP 8.5 in production mode. In XenForo's debug mode, its own code triggers a PHP 8.5 deprecation ("null as array offset") that turns every page into a 500, so don't debug a forum on 8.5 yet. Switching PHP 8.5 -> 8.4 -> 8.5 with `--upgrade-php` worked both ways with the site up.
