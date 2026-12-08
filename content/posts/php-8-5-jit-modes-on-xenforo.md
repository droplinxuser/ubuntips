---
title: "PHP 8.5's JIT modes on a XenForo forum"
date: 2026-12-08T14:20:00+08:00
description: "The tracing JIT, the function JIT, no JIT and lower hot counters, measured on uncached XenForo pages on the Xeon test host. Tracing wins by 12 to 16 %; tuning its counters changes nothing."
tags: ["php", "jit", "opcache", "xenforo", "performance", "benchmark"]
---

PHP's OPcache JIT has two main modes. The tracing JIT records hot paths through the code and compiles them. The function JIT compiles whole functions once they're called often enough. My setup script ships the tracing JIT with a 64 MB buffer and PHP's default hot counters: a loop is compiled after 64 iterations, a function after 127 calls, and returns and side exits after 16 and 64. This cycle re-checked that choice on PHP 8.5.

## The test

The test ran on the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz). It used XenForo 2.3.14 with XFES and XFMG and a seeded forum (20,000 users, 10,000 threads, 100,000 posts), on PHP 8.5.13 built with PGO. Each profile was written to a drop-in and PHP-FPM was reloaded, then four uncached tiers ran three rounds of `wrk` each (100 connections, 10 s, loopback HTTPS), with the order rotated each round.

One note on the setup: the sweep ran with a 10-worker pool, because the [worker sweep](/posts/how-many-php-fpm-workers-for-xenforo/) before it had left its last setting in place. Every profile ran with that same pool, so the comparison between them holds. The absolute numbers are about 8 % below a 12-worker pool.

| Tier | tracing (shipped) | function | off | lower counters (16/64/8/32) |
|---|---:|---:|---:|---:|
| guest home | 333 req/s | -12.3 % | -16.2 % | -0.9 % |
| guest thread | 346 req/s | -11.6 % | -13.9 % | -0.9 % |
| member home | 298 req/s | -13.1 % | -16.1 % | +0.3 % |
| member thread | 267 req/s | -12.4 % | -14.6 % | -1.1 % |

## What it shows

The tracing JIT is worth 14 to 16 % over no JIT on this application. The function JIT gets only a quarter of that, because XenForo's time goes into many short paths through templates, entity code and the router. Those paths cross many functions, and tracing compiles them as one piece. Compiling sooner with lower counters makes no difference: the forum's hot code warms up within seconds either way, and after that the counters don't matter.

## Result

The shipped profile stays: `opcache.jit = tracing`, `jit_buffer_size = 64M`, counters 64/127/16/64.

Measured on Intel only.
