---
title: "A PHP queue deeper than your visitors' patience"
date: 2026-12-16T09:45:00+08:00
description: "With PHP-FPM's listen.backlog at 49,152, a XenForo server at 1.5 times its capacity answered 8,608 pages in a minute, then nobody. With 128 waiting requests per worker it answered 22,717 and was back to normal in under 4 seconds. Normal load doesn't change."
tags: ["php-fpm", "xenforo", "benchmark"]
---

My setup script gives PHP-FPM a very deep queue: `listen.backlog = 49152` on a 12-thread server. The idea was that no request should ever be refused. I had never measured what that does when more visitors arrive than PHP can serve.

## Why the usual benchmark misses it

`wrk` keeps a fixed number of connections and waits for each answer before it sends the next request. With 100 connections the queue never holds more than about 100 requests, so its maximum length can't matter:

| Tier (100 connections) | queue 49,152 | queue 1,536 |
|---|---:|---:|
| guest home (uncached) | 412 req/s | 409 |
| guest thread (uncached) | 510 | 510 |
| member home | 369 | 370 |
| member thread | 389 | 390 |

Real visitors don't wait for each other. They keep arriving, and they leave when a page takes too long. So I wrote a small load generator that sends new requests at a fixed rate and drops each one after 10 seconds.

## At 1.5 times capacity

The server is a Xeon E-2236 with its clock pinned at 3.6 GHz, running XenForo 2.3 on PHP 8.6 with 12 workers. It renders about 400 uncached guest pages a second. I sent 600 a second for 60 seconds, three rounds per setting with the order rotated. Medians:

| Queue | answered | refused (502) | gave up | median wait of those answered | normal again after |
|---|---:|---:|---:|---:|---:|
| 49,152 | 8,608 | 0 | 27,392 | 4.9 s | 33.6 s |
| 1,536 (128 per worker) | 22,717 | 13,283 | 0 | 4.4 s | 3.7 s |
| 768 (64 per worker) | 22,083 | 13,917 | 0 | 2.2 s | 1.9 s |
| 384 (32 per worker) | 21,663 | 14,337 | 0 | 1.1 s | 0.9 s |

With the deep queue, the first 10 seconds look perfect: everybody gets a page. After about 13 seconds nobody does. Every request now waits longer than 10 seconds, so by the time PHP reaches it, the visitor has left. PHP renders the page anyway, at full speed, for no one. After the flood stops, the server needs another half a minute to work through requests nobody is waiting for.

With a short queue the server keeps answering at its full rate. The visitors who don't fit get an error at once instead of a blank tab.

## The price of a short queue

A short queue also refuses requests in a burst that a deep one would absorb. 2,000 requests within 2 seconds:

| Queue | answered | refused |
|---|---:|---:|
| 49,152 | 2,000 | 0 |
| 1,536 | 2,000 | 0 |
| 768 | 1,422 | 578 |
| 384 | 1,034 | 966 |

128 per worker takes the whole burst and still keeps the wait under 5 seconds here. That is the value I picked for pages like these, at about 30 ms of work each. On slower pages the same queue means a longer wait.

There is one case where the deep queue is kinder: PHP stalls, and requests past the limit get a 502 where they would otherwise have waited and then loaded. I tested that too, by locking a table every page needs. Visitors give up after 15 seconds; medians of three rounds:

| Arriving, lock held | queue 49,152: answered | queue 1,536: answered |
|---|---:|---:|
| 100 a second, 10 s | all 6,000 | all 6,000 |
| 300 a second, 10 s | all 18,000 | 16,667 |
| 100 a second, 30 s | 4,121 of 6,000 | 3,060 of 6,000 |

So a short stall at ordinary traffic costs nothing, and a long one costs about a quarter of the pages that would still have arrived in time. I took that trade: version 1.22.77 of the script sets 128 per worker.

The test also turned up a bug. The script's watchdog took a full queue as a sign that PHP was busy. With a deep queue that was nearly always true. With a short one, a PHP that hangs completely fills its queue in seconds and would never have been restarted. The watchdog now also checks that PHP is using CPU or switching between tasks before it calls a full queue "busy".

## What else didn't matter

The same audit tested two other settings, again with 100 connections and three rounds:

* **Valkey with 2 or 4 I/O threads:** -0.3 to +0.8 %, which is noise. Valkey spends about 0.2 ms of CPU per page, so there is nothing to spread over threads.
* **`memory_limit` at 128 MB instead of 512 MB:** -0.5 to 0 %. It is a ceiling, not a reservation. Forum pages peaked at 12 to 18 MB and a stylesheet build at 35 MB, so lowering it frees nothing.

## Try it

The load generator is [`overload.py`](https://github.com/droplinxuser/ubuntu-setup-script/blob/main/tests/stress-site/overload.py) in the script's repository, and the raw method is in the 1.22.76 audit report next to it. If you test your own server, look at how many visitors were answered in time, not at how few errors you got. The setting with no errors at all was the worst one here.
