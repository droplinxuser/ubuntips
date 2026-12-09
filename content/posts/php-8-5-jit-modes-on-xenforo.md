---
title: "PHP 8.5's JIT modes on a XenForo forum"
date: 2026-12-08T14:20:00+08:00
description: "I compared the tracing JIT, the function JIT, no JIT and lower hot counters on uncached XenForo pages. Tracing wins by 12 to 16 %, and tuning its counters changes nothing."
tags: ["php", "jit", "opcache", "xenforo", "performance", "benchmark"]
---

PHP's OPcache JIT has two main modes. The tracing JIT records hot paths through the code and compiles those. The function JIT compiles whole functions once they've been called often enough. My setup script ships the tracing JIT with a 64 MB buffer and PHP's default hot counters: a loop gets compiled after 64 iterations, a function after 127 calls, and returns and side exits after 16 and 64. This cycle I re-checked that choice on PHP 8.5.

## Setup

I used the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz) with XenForo 2.3.14, XFES and XFMG, and a seeded forum of 20,000 users, 10,000 threads and 100,000 posts. PHP was 8.5.13 built with PGO. For each profile I wrote a drop-in, reloaded PHP-FPM, and ran four uncached tiers with `wrk` (100 connections, 10 s, loopback HTTPS), three rounds each with the order rotated.

The sweep ran with a 10-worker pool, because the [worker sweep](/posts/how-many-php-fpm-workers-for-xenforo/) before it had left its last setting in place. Every profile ran with that same pool, so the comparison between them holds, but the absolute numbers are about 8 % below a 12-worker pool.

| Tier | tracing (shipped) | function | off | lower counters (16/64/8/32) |
|---|---:|---:|---:|---:|
| guest home | 333 req/s | -12.3 % | -16.2 % | -0.9 % |
| guest thread | 346 req/s | -11.6 % | -13.9 % | -0.9 % |
| member home | 298 req/s | -13.1 % | -16.1 % | +0.3 % |
| member thread | 267 req/s | -12.4 % | -14.6 % | -1.1 % |

## Why tracing wins here

On this application the tracing JIT is worth 14 to 16 % over no JIT, and the function JIT gets only about a quarter of that. XenForo spends its time in many short paths through templates, entity code and the router. Those paths cross a lot of functions, and tracing compiles each one as a single piece. Lowering the counters so code compiles sooner didn't help. The forum's hot code warms up within seconds anyway, and after that the counters don't matter.

So the shipped profile stays: `opcache.jit = tracing`, `jit_buffer_size = 64M`, counters 64/127/16/64.

Measured on Intel only.
