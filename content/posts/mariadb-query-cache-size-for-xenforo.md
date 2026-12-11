---
title: "MariaDB's query cache for XenForo: on, and 56 MB is enough"
date: 2026-12-11T20:05:00+08:00
description: "With a writer posting replies twice a second, the query cache still made member pages up to 10 % faster. 128 MB and 256 MB did no better than 56 MB."
tags: ["mariadb", "xenforo", "benchmark"]
---

The MariaDB query cache is often called useless under writes, because every write to a table throws away every cached result that read it. My setup script turns it on with 56 MB, so I tested whether that still holds on a busy forum, and whether a bigger cache would help.

## The test

A Xeon E-2236 test host with XenForo 2.3 (10,000 threads), PHP 8.5 and MariaDB 11.8, clock pinned at 3.6 GHz. A background writer posted a reply every half second to a random thread, so the cache was invalidated constantly.

Each tier ran 30 seconds after a 15-second warm-up. Pages were picked at random from 5,000 threads, as a guest and as a member, plus the member home page. There were five arms, changed live with `SET GLOBAL`: off, 56 MB, 128 MB, 256 MB, and 56 MB with a 256 KB result limit. Three rounds each. req/s per round:

| Tier | off | 56 MB | 128 MB | 256 MB |
|---|---|---|---|---|
| guest, random thread | 306* / 369 / 367 | 380 / 379 / 375 | 379 / 380 / 377 | 380 / 380 / 377 |
| member, random thread | 258* / 279 / 277 | 280 / 280 / 285 | 279 / 280 / 286 | 280 / 281 / 286 |
| member home | 314 / 327 / 324 | 354 / 352 / 365 | 352 / 354 / 360 | 343 / 353 / 367 |

\* the first arm of the first round, still warming up.

* **On beats off** on every tier: about +3 % for random guest threads, +1.5 % for random member threads, and about +10 % for the member home page, which repeats the same queries.
* **Size doesn't matter here.** 128 and 256 MB are within noise of 56 MB, and the 256 KB result limit changed nothing either.
* **The cache never filled.** It held about 2,300 queries and never pruned one for lack of memory; 56 MB still had about 33 MB free.

## Result

No change. The query cache stays on at 56 MB, the script's default since 1.22.36.
