---
title: "Closing the Anubis fail-open path without losing a request"
date: 2026-12-08T14:40:00+08:00
description: "Release 1.22.52 puts rate limits on the Anubis gate's fail-open path, denies PHP file names in another letter case and sandboxes SVG files. A four-arm A/B on the Xeon test host: every tier within 1 % of the old tree, gate on or off."
tags: ["nginx", "anubis", "xenforo", "security", "performance", "benchmark"]
---

The [Anubis gate](/posts/anubis-back-for-uncached-php-pages-only/) that shipped in the previous release stands in front of uncached PHP pages only. Cached pages never reach it. It was built to fail open: if Anubis is down or takes longer than two seconds to answer, nginx serves the page rather than shut out every visitor. An audit of that design found the gap you'd expect. A client with a junk pass cookie skipped the page counter, and while Anubis was down, every one of its requests reached PHP with no limit at all.

## What changed

Release 1.22.52 and its nginx tree close that path and a few smaller ones:

- The fail-open path is rate-limited per address: a burst of 30, then 2 requests a second. Anubis's own pages get 5 a second after a burst of 20, and the internal check URL now answers 404 from outside.
- PHP file names in another letter case, such as `.PHP` or `.Php`, are denied. Before, nginx served them as plain files, source code included.
- SVG files get a sandbox `Content-Security-Policy`, so a script inside an uploaded SVG can't run on the forum's origin.
- XenForo's cached helper scripts (`proxy.php`, `css.php` and two others) follow the same cookie rules as cached pages. They no longer pass a guest's whole Cookie header to PHP while the answer might be stored for everyone.
- The Centrifugo token route is limited per address, as well as per session cookie.

Each fix has a probe in the repository's test suites. The fail-open probe, for example, stops Anubis, checks that a junk cookie still gets pages, then floods the gate until it answers 429.

## The test

Rate limits, extra `map` blocks and another location all cost something per request, so the release had to show that the fixes cost nothing measurable. The A/B ran on the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz), against a seeded XenForo 2.3.14 forum. It had four arms: the old and the new nginx tree, each with the gate off and on, on the same PHP, MariaDB and Valkey. Each arm got three rounds of `wrk` (100 connections, 10 s, loopback HTTPS), with the arm order rotated each round.

| Tier | old tree, gate off | new, off | old, on | new, on |
|---|---:|---:|---:|---:|
| guest home (cached) | 139,331 req/s | -0.6 % | +0.2 % | 0.0 % |
| guest thread (cached) | 106,285 req/s | +1.0 % | +0.6 % | -0.8 % |
| guest home (uncached) | 393 req/s | +0.8 % | 0.0 % | +0.3 % |
| guest thread (uncached) | 394 req/s | -1.0 % | -0.5 % | -0.5 % |
| member home | 352 req/s | 0.0 % | 0.0 % | 0.0 % |
| member thread | 302 req/s | 0.0 % | 0.0 % | -0.3 % |
| pass holder, thread (uncached) | 395 req/s | -0.8 % | -0.8 % | -0.8 % |

## What it shows

No arm moves any tier by more than 1 %, and every change falls inside the spread between rounds. That includes the uncached tiers, where the gate's maps and limits run on every request. An uncached page costs PHP about 26 ms of CPU time, and the new rules add a handful of hash lookups in nginx to that. Cached pages are served before the gate is consulted, so they don't see it at all.

## Result

The fixes ship in 1.22.52 with nginx tree 1.7.11, and the gate remains opt-in. If you turned it on with `--optimize anubis=on`, that choice now also survives later `--optimize` runs. In 1.22.51 the second plain run dropped it.

Measured on Intel only.
