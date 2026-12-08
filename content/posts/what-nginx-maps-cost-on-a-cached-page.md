---
title: "What nginx maps and regex cost on a cached XenForo page"
date: 2026-12-08T19:40:00+08:00
description: "A CPU profile of nginx serving a cached XenForo page at 140,700 requests a second: every map lookup, regex match and variable together are about 10 % of the workers' CPU. TLS, TCP and the kernel take the rest."
tags: ["nginx", "xenforo", "performance", "benchmark"]
---

My nginx configuration decides a lot per request before it serves a cached XenForo page. Maps work out whether the visitor is a guest, what goes into the cache key and which encoding was asked for. Regex locations route the URL, and a few `if` blocks guard edge cases. It is easy to suspect that this routing is what limits a cached page, so I profiled it.

## The test

The host was a Xeon E-2236 (clock pinned at 3.6 GHz). wrk ran the cached forum home page over loopback HTTPS with 4 threads and 100 connections, and the page came from the cache (`X-Cache-Status: HIT`). For 15 seconds in the middle of the 25-second run, `perf record` sampled the nginx workers at 999 Hz. The run served 140,719 requests a second.

## What it shows

nginx's own code was 53 % of the samples. The rest was the kernel (TCP, the socket layer, page allocation) and OpenSSL. Within nginx, the routing functions came to:

| Function | Share of samples |
|---|---:|
| `ngx_http_complex_value` | 2.6 % |
| `ngx_http_get_indexed_variable` | 1.7 % |
| `ngx_hash_find_combined` | 1.2 % |
| `ngx_http_map_find` | 1.2 % |
| `pcre2_match_8` and `pcre2_jit_match_8` | 1.6 % |
| `ngx_http_regex_exec`, `ngx_regex_exec` | 1.0 % |
| script copy and `if` codes | 1.1 % |

That is about 10 % of the workers' samples, or roughly 5 % of the host's CPU. `pcre_jit` is on; `pcre2_match_8` is the wrapper that calls the JIT code.

## Result

Removing every map and regex would gain at most a few percent, and the release before this one had already removed each construct one at a time and measured them: none moved throughput beyond the run-to-run spread. A cached page here is limited by TLS and TCP, not by routing. I left the configuration unchanged.
