---
title: "How many PHP-FPM workers a 12-thread XenForo server wants"
date: 2026-12-08T14:10:00+08:00
description: "A worker-count sweep on the Xeon test host with a seeded XenForo forum: one worker per CPU thread is the peak. Ten workers lose 8 %, and 14, 16 or 20 gain nothing."
tags: ["php", "php-fpm", "xenforo", "performance", "benchmark"]
---

My setup script runs PHP-FPM with a static pool of one worker per CPU thread. The idea is that a PHP request is almost all CPU work, so more workers than threads just queue behind each other. But a request also waits on MariaDB, Valkey and Elasticsearch, and while one worker waits, a spare worker could use the CPU. This cycle I measured whether a few extra workers fill those gaps.

## The test

The test ran on the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz). It used XenForo 2.3.14 with XFES and XFMG, seeded with 20,000 users, 10,000 threads and 100,000 posts, on PHP 8.5 with the tracing JIT. Four tiers bypass the page cache, so every request runs PHP: guest home and guest thread (with a session cookie), and member home and member thread. Each worker count ran three rounds of `wrk` (100 connections, 10 s, loopback HTTPS), with the order rotated each round.

| Tier | 12 workers | 10 | 14 | 16 | 20 |
|---|---:|---:|---:|---:|---:|
| guest home | 359 req/s | -7.8 % | -0.6 % | 0.0 % | -1.1 % |
| guest thread | 374 req/s | -8.3 % | -0.8 % | -0.3 % | -0.5 % |
| member home | 325 req/s | -8.0 % | -0.9 % | -0.6 % | -1.2 % |
| member thread | 287 req/s | -7.3 % | +0.3 % | +0.3 % | 0.0 % |

## What it shows

Below one worker per thread, throughput falls almost in proportion: ten workers on twelve threads lose about 8 %. That's less than the 1/6 of the threads they leave out, because nginx, MariaDB and the load generator use part of that CPU anyway. Above it, nothing moves. A profile at twelve workers explains why: PHP takes about 79 % of the CPU and MariaDB about 3 %, and the host sits idle only about 3 % of the time. The waits are too short and too few for extra workers to find work, and the extra workers add memory and context switches.

## Result

One worker per CPU thread stays the default. The sweep ran on a forum whose database fits in memory. A server whose queries wait on disk could behave differently, and that's the case where it's worth repeating this sweep.

Measured on Intel only.
