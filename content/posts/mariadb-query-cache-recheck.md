---
title: "MariaDB query cache, re-checked on a XenForo forum"
date: 2026-12-09T11:15:00+08:00
description: "Switching MariaDB's query cache off again costs 7.9-9.1 % on every uncached XenForo page tier, so the setup script keeps it on."
tags: ["mariadb", "xenforo", "benchmark"]
---

My setup script turns MariaDB's query cache on for XenForo hosts, which goes against most tuning advice. One result this cycle made me check it again: right after a MariaDB restart (which empties the cache), member thread pages ran at 256 requests a second, against 240 in the baseline. That could have meant the cache was costing more than it saved.

## The test

The cache was switched on or off at runtime (`query_cache_type`, then `RESET QUERY CACHE`). Each arm then ran the six page tiers with wrk over loopback HTTPS (100 connections, 10 seconds per tier), three rounds in rotated order. The host was a Xeon E-2236 with its clock pinned at 3.6 GHz.

| Tier | cache on | cache off |
|---|---:|---:|
| guest home (cached by nginx) | 145,566 | 146,552 (+0.7 %) |
| guest thread (cached by nginx) | 106,969 | 108,502 (+1.4 %) |
| guest home (uncached) | 416 | 380 (-8.7 %) |
| guest thread (uncached) | 318 | 293 (-7.9 %) |
| member home | 364 | 331 (-9.1 %) |
| member thread | 243 | 222 (-8.6 %) |

## Result

Every page that reaches PHP is 8-9 % slower without the cache, so it stays on. The faster pages right after a restart came from something else, not the query cache. XenForo issues the same small queries on every page view, which is what the query cache serves well.
