---
title: "How a 404 rate limiter brought XenForo's own 404 page back"
date: 2026-12-11T20:15:00+08:00
description: "A server-wide error_page for the 404 limiter switched off my nginx patch that answers XenForo's 404s with a small neutral page. The fix is 1.6-2.6 % faster on XenForo 404s on a Xeon, sends about 11 times fewer bytes, and leaves other pages unchanged on Intel and AMD."
tags: ["nginx", "xenforo", "benchmark"]
---

Since 1.22.46 my nginx build answers a PHP application's HTML 404 with nginx's own small neutral 404 page (about 1.3 KB) instead of XenForo's full "Oops! We ran into some problems." page (about 22-70 KB). Recently, forums showed XenForo's page again.

## Why

On 2026-12-08 the nginx tree gained a 403/404 rate limiter. It sits at the server level:

```nginx
error_page 404 = @limit_req_404;
```

nginx copies a server's `error_page` list into every location that has no list of its own. My patch skips any location with an `error_page 404`, because that usually means the operator routes 404s somewhere on purpose. After the limiter arrived, that was every PHP location, so the patch stepped aside everywhere.

My test host didn't show it. Its XenForo site runs the Anubis gate, whose locations carry their own `error_page` lists, so they inherit nothing. Only forums without the gate were affected.

## The fix

The patch now ignores the limiter's own `@limit_req_404` line and sends the page directly, skipping the `error_page` step. A PHP 404 is therefore still not counted by the limiter, which keeps counting the 403s and 404s nginx itself produces. Any other `error_page 404` still keeps the application's page.

On the test host with the gate off:

* missing threads and unknown routes get the neutral page (guest, cached repeat, member, gzip);
* JSON, POST and the per-site opt-out keep XenForo's response;
* 30 distinct XenForo 404s from one outside address all stay 404;
* 30 nginx 404s reach 429 after 19, as before.

## Speed

Xeon E-2236, clock pinned at 3.6 GHz, XenForo 2.3 on PHP 8.5, old and new nginx binaries swapped. The first run had 3 rounds with the old binary first; the second had 5 rounds with the new one first. Median req/s:

| Tier | old, run 1 | new, run 1 | new, run 2 | old, run 2 |
|---|---:|---:|---:|---:|
| guest home (cached) | 141,111 | 143,760 | 141,325 | 143,578 |
| guest thread (cached) | 108,049 | 108,543 | 107,678 | 107,105 |
| member home | 332 | 332 | 333 | 333 |
| member thread | 286 | 295 | 295 | 296 |

The cached tiers swap places with run order, so they are equal: across all 8 rounds both binaries have a median of about 142,000 req/s on the cached home page. The first run showed a higher p99 for the new binary on cached pages. It went away when the new binary ran first (0.81 ms against 0.99 ms).

**Random missing threads, every request reaching PHP** (50 connections, 30 s):

| Run | old req/s | new req/s |
|---|---|---|
| 1 (old first; nginx stopped after round 2, see below) | 1,202, 1,211 | 1,224 |
| 2 (new first) | 1,212, 1,203, 1,211 | 1,230, 1,234, 1,229 |

The new binary is 1.6-2.6 % faster here and sends about 72 MB instead of 810 MB in the same 30 seconds.

In the first run, swapping binaries with a plain restart hit systemd's start-rate limit and left nginx stopped, so that run's 404 tier stopped after one and a half rounds. The second run resets the counter before each restart.

## On AMD

The same two recipes, built the same way on an AMD EPYC 7401P (no LTO, no profile data), each with a private nginx and PHP-FPM on their own CPUs. A small PHP script returns a 20 KB HTML 404 page, and the new binary replaces it with the 1.3 KB one. Median req/s over 5 rounds, static files over 9:

| Tier | old | new |
|---|---:|---:|
| static file | 143,292, p99 2.5 ms | 144,467, p99 2.3 ms |
| PHP page (200) | 45,522 | 46,532 |
| PHP 404 | 36,084, p99 2.1 ms | 54,217 (+50 %), p99 1.5 ms |

This server's clock isn't pinned, so single rounds of the static tier swing by 30,000 req/s. That is why it got 9 rounds. The gain on PHP 404s is much larger than on the Xeon because this test has no XenForo work behind the 404, only the transfer of the page itself.
