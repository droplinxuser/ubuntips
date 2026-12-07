---
title: "A guest cache without one visitor's CSRF token, and a 403/404 limiter, at no cost"
date: 2026-12-08T03:05:00+08:00
description: "Release 1.22.50 of my setup script fixes a XenForo guest-cache leak that put one visitor's CSRF token into every cached page, lets HEAD and GET share one cache entry, and rate-limits the 403 and 404 answers nginx produces. A rotated A/B of the whole nginx tree on the Xeon test host: every tier within -0.5 to +0.3 %."
tags: ["nginx", "xenforo", "security", "fastcgi-cache", "rate-limiting", "performance", "benchmark"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) puts a five-minute FastCGI cache in front of every XenForo forum it hosts, for guests only. Release 1.22.50 changes three things on that path. This post covers what changed and the A/B that checked it cost nothing.

Short version: **no tier lost throughput.** The cached tiers moved -0.1 and -0.5 %, the PHP tiers -0.2 to +0.3 %, and p99 on both cached tiers went down.

## What changed

**One visitor's CSRF token was in the shared page.** The cached location passed the visitor's whole `Cookie` header to PHP. XenForo derives the token it embeds in a page from the visitor's `xf_csrf` cookie, so whichever guest happened to fill the cache decided the token every later guest received. It wasn't exploitable on its own: XenForo's keep-alive hands each guest a fresh token before any form posts. But a token tied to one person's cookie has no business in a shared page. PHP now gets only the three cookies the cache key carries (style, style variation, language), so a stored page holds a token that matches nobody's cookie. A new probe checks exactly that: the token in a stored page must not validate a login for the cookie of the guest who stored it.

**HEAD and GET share one cache entry.** The request method was part of the cache key, so a HEAD request (link checkers, uptime monitors, some crawlers) got an entry of its own. The cached locations now send PHP a `GET` for a HEAD, and nginx drops the body on the way out. The key no longer carries the method. A HEAD-first sequence therefore stores the whole page, and the next GET gets it. "GET after two HEADs gets the whole page" is now one of the checks, because an empty page served to real visitors from a HEAD-filled entry is the failure that matters here.

**403 and 404 answers are rate-limited per address.** Every 403 or 404 that nginx itself produces now goes through a named location with its own `limit_req` zone. That's 30 denials a minute after a burst of 20, and 2 misses a second after a burst of 120; past that the answer is 429. Scanners probing `/.git/config`, `/wp-login.php` on a forum or a few hundred backup-file names now hit a wall quickly. A real visitor following a dead link never comes close. IPv6 counts per /64 and loopback is exempt. PHP's own 404 pages (a deleted thread) pass untouched. Archives (`.zip`, `.tar.gz`, `.7z` and the like) are also denied at any depth now, not only at the web root.

The limiter's first version didn't limit anything. `error_page 403 = @name` re-enters the request at nginx's rewrite phase, and the named location answered with `return 403`. `return` runs in the rewrite phase, before `limit_req` gets its turn, so every request was answered before it could be counted. The shipped version answers with `deny all` (access phase) and `try_files ... =404` (content phase), both after `limit_req`. The probe confirms it on the real stack: the first 429 for a 403 arrives at attempt 22, and for a 404 at attempt 123. Both are where the burst sizes put them.

## The benchmark

The whole 1.22.49 nginx configuration tree against the 1.22.50 tree on the Xeon E-2236 test host (6 cores, 12 threads). The binaries, PHP and the forum were the same for both arms; only `/etc/nginx` was swapped and reloaded between them. XenForo 2.3.14 with 20,000 seeded users, `wrk` over loopback HTTPS, 100 connections for 10 s per tier. The CPU clock was pinned at 3.6 GHz, the arm order rotated every round, and the guest cache emptied before each arm.

All six tiers, three rounds (median, with min-max):

| Tier | 1.22.49 req/s | 1.22.50 req/s | p99 |
|---|---:|---:|---:|
| guest home (cached) | 140,633 [138,681-140,896] | 136,758 (-2.8 %) [136,738-141,461] | 1.44 → 0.93 ms |
| guest thread (cached) | 130,963 [130,656-131,741] | 130,096 (-0.7 %) [129,689-131,356] | 1.08 → 1.40 ms |
| guest home (uncached) | 409 [407-410] | 408 (-0.2 %) [408-409] | 286 → 302 ms |
| guest thread (uncached) | 517 [507-520] | 517 (0.0 %) [516-518] | 204 → 212 ms |
| member home | 339 [338-339] | 340 (+0.3 %) [338-340] | 394 → 380 ms |
| member thread | 369 [366-369] | 369 (0.0 %) [368-372] | 329 → 324 ms |

The -2.8 % on the cached home page was the one number that needed a second look. The two arms' ranges overlap (the new tree's best round beat the old tree's median), so three rounds couldn't tell a real loss from noise. The two cached tiers ran six more rounds:

| Tier | 1.22.49 req/s | 1.22.50 req/s | p99 |
|---|---:|---:|---:|
| guest home (cached) | 140,474 [138,179-141,064] | 140,271 (-0.1 %) [138,438-142,535] | 1.22 → 0.99 ms |
| guest thread (cached) | 131,217 [129,636-131,966] | 130,496 (-0.5 %) [129,717-131,359] | 1.53 → 1.13 ms |

That settles it: a tie on both. p99 went down on both cached tiers, which fits the HEAD change, though the effect is small enough that I wouldn't claim it. The uncached and member tiers render in PHP and never touch the changed lines on a 200, and they moved by at most 0.3 %.

My rule is that a change may not make any tier slower beyond noise. This one passes, so all three changes ship as they are, with nothing to opt out of.

## What wasn't measured

This run was Intel only; the AMD machine I used for earlier cycles is gone. The other changes in 1.22.50 aren't on this page path and weren't part of the A/B: InnoDB full-text cache sizing for XenForo's MySQL search, PGO training from live traffic, and memory-plan fixes. The full-text settings take effect at the next MariaDB restart.
