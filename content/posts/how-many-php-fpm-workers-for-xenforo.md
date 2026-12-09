---
title: "How many PHP-FPM workers a 12-thread XenForo server wants"
date: 2026-12-08T14:10:00+08:00
description: "I swept the PHP-FPM worker count on a seeded XenForo forum. One worker per CPU thread was the peak; ten workers lost about 8 %, and 14, 16 or 20 gained nothing."
tags: ["php", "php-fpm", "xenforo", "performance", "benchmark"]
---

My setup script runs PHP-FPM with a static pool of one worker per CPU thread. The reasoning is that a PHP request is almost all CPU work, so workers beyond the thread count just queue behind each other. But a request also waits on MariaDB, Valkey and Elasticsearch, and while one worker waits, a spare one could use the CPU. I wanted to know whether a few extra workers fill those gaps.

## Setup

I used the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz) with XenForo 2.3.14, XFES and XFMG, seeded with 20,000 users, 10,000 threads and 100,000 posts, on PHP 8.5 with the tracing JIT. Four tiers bypass the page cache so every request runs PHP: guest home and guest thread (with a session cookie), member home and member thread. Each worker count got three rounds of `wrk` (100 connections, 10 s, loopback HTTPS), with the order rotated each round.

| Tier | 12 workers | 10 | 14 | 16 | 20 |
|---|---:|---:|---:|---:|---:|
| guest home | 359 req/s | -7.8 % | -0.6 % | 0.0 % | -1.1 % |
| guest thread | 374 req/s | -8.3 % | -0.8 % | -0.3 % | -0.5 % |
| member home | 325 req/s | -8.0 % | -0.9 % | -0.6 % | -1.2 % |
| member thread | 287 req/s | -7.3 % | +0.3 % | +0.3 % | 0.0 % |

## Reading the numbers

Below one worker per thread, throughput drops almost in proportion. Ten workers on twelve threads lose about 8 %, a bit less than the 1/6 of the threads they leave unused, because nginx, MariaDB and the load generator take part of that CPU anyway.

Above one per thread, nothing moves. A profile at twelve workers shows why: PHP uses about 79 % of the CPU, MariaDB about 3 %, and the host is idle only about 3 % of the time. The waits are too short and too rare for extra workers to find anything to do, and they cost memory and context switches.

So one worker per CPU thread stays the default. This forum's database fits in memory, though. On a server whose queries wait on disk the answer could differ, and that's where I'd repeat the sweep.

Measured on Intel only.
