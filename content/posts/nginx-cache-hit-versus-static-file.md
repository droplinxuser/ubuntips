---
title: "An nginx cache hit costs no more than a static file"
date: 2026-12-10T05:10:00+08:00
description: "Serving the same 15 KB page as a cache hit and as a plain file differed by 1-2 %, inside the noise. Trimming the guest cache's maps and if blocks can't make cached pages measurably faster."
tags: ["nginx", "fastcgi-cache", "xenforo", "performance", "benchmark"]
---

The XenForo guest cache in my nginx tree has grown about a dozen `map` blocks: cookie checks, URI exclusions, encoding keys, upstream `Set-Cookie` guards. A cached request also takes two internal redirects. `try_files` hands it to `/index.php`, an `if` returns 418, and `error_page` sends that to a named location. Before rewriting any of that, I wanted to know the most it could cost.

## Same bytes, two routes

I saved the cached home page's gzip body (15,082 bytes) as a file in the document root. That gave two routes with identical responses: the cache hit, and the file served directly from the static location, with no maps, no `if` and no redirect. I ran loopback `wrk` with 100 connections for 8 s, three rounds alternating, on the Xeon E-2236 test host:

| Round | Cache hit | Static file |
|---:|---:|---:|
| 1 | 143,882 | 147,244 |
| 2 | 145,278 | 147,098 |
| 3 | 146,948 | 146,125 |

The gap is 1-2 % and one round goes the other way. That's inside the run-to-run noise, which is about 3 % on these tiers.

## Where the time goes

A BOLT profile of the nginx workers under mixed load agrees. AES-GCM encryption (`_aesni_ctr32_ghash_6x`) carries more branch samples than everything else combined. Variable evaluation (`ngx_http_complex_value`, `ngx_http_map_find`, `pcre2_match`) comes a distant second. Cached pages here are bound by TLS, not by configuration.

So I left the maps alone. A rewrite could save at most the 1-2 % measured here, too little to show up in a benchmark, while adding risk to the logic that decides what a guest may see from the cache.
