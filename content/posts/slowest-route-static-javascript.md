---
title: "The slowest route on my XenForo origin was a JavaScript file"
date: 2026-12-10T05:05:00+08:00
description: "A route survey of 20 URLs found that XenForo's 182 KB core JavaScript, compressed on every request, served 5,700 req/s, against 147,000 for a cached forum page."
tags: ["nginx", "brotli", "gzip", "xenforo", "performance", "benchmark"]
---

My setup script's nginx tree has spent months on the forum pages themselves: the guest cache, the rate limiters, the Anubis gate. This time I measured every kind of route the origin serves, to see whether one was slower than its class.

## The survey

There were 20 URLs on a seeded XenForo 2.3 forum on the Xeon E-2236 test host: cached pages, `css.php`, static JavaScript, `robots.txt`, a 404, a login page, denied paths and redirects. Each got loopback `wrk` with 32 connections for 5 s, after two priming requests. I ran it twice, once without an `Accept-Encoding` header and once with a browser's (`gzip, deflate, br, zstd`).

Most routes behaved. A cached home page (15 KB gzip) served 147,000 req/s, a denied probe around 220,000, and the HTTP-to-HTTPS redirect 420,000. The guest `/search/` page answered 143 req/s, but that's on purpose: XenForo answers guests with a 403, and the 403 limiter allows 20 a minute per address.

The surprise was static JavaScript:

| Route | No `Accept-Encoding` | Browser `Accept-Encoding` |
|---|---:|---:|
| cached home page (111 KB, 15 KB gzip) | 39,013 | 147,143 |
| `preamble.min.js` (4 KB) | 172,764 | 105,340 |

A 4 KB file on disk served slower than a 15 KB page from the cache, but only when the client asked for compression.

## Compression per request

The tree stores cached pages already gzipped, so a cache hit just copies bytes. Static files are compressed by nginx on every request: Brotli level 1, or gzip level 4 for clients without Brotli. XenForo's main bundle shows what that costs (`core-compiled.js`, 182 KB):

| Encoding | Bytes sent | req/s |
|---|---:|---:|
| none | 181,837 | 25,386 |
| `br` (level 1) | 62,702 | 5,684 |
| `gzip` (level 4) | 56,356 | 2,706 |

Each Brotli response costs about 2 ms of CPU, and each gzip response more than 4 ms. ngx_brotli already shrinks its window to the file size, so `brotli_window` doesn't change this.

## Why I haven't changed it yet

The usual fix is to compress the files ahead of time and serve the `.br`/`.gz` copies (`brotli_static`, `gzip_static`). My script shipped exactly that until version 1.22.1, and I removed it on purpose. Compressed copies go stale the moment XenForo or an add-on updates a file, and nginx doesn't compare modification times.

A cache of compressed responses would avoid stale copies. nginx would proxy the static location to itself and store the result, revalidated against the file. That's a new moving part, though. Behind Cloudflare, the edge already caches these files, and XenForo sends them with a 30-day `immutable` lifetime, so each visitor fetches them about once. I'm recording the cost here and deciding on the design separately.
