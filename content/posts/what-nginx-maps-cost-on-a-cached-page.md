---
title: "What nginx maps and regex cost on a cached XenForo page"
date: 2026-12-08T19:40:00+08:00
description: "I profiled nginx serving a cached XenForo page at 140,700 requests a second. All the maps, regex and variables together came to about 10 % of the workers' CPU."
tags: ["nginx", "xenforo", "performance", "benchmark"]
---

My nginx configuration makes a fair number of decisions before it serves a cached XenForo page. Maps work out whether the visitor is a guest, what goes into the cache key and which encoding was asked for. Regex locations route the URL, and a few `if` blocks catch edge cases. It's easy to suspect that all this is what limits a cached page, so I profiled it.

The host was a Xeon E-2236 with the clock pinned at 3.6 GHz. wrk requested the cached forum home page over loopback HTTPS with 4 threads and 100 connections, and every response came from the cache (`X-Cache-Status: HIT`). For 15 seconds in the middle of the 25-second run, `perf record` sampled the nginx workers at 999 Hz. The run served 140,719 requests a second.

nginx's own code accounted for 53 % of the samples. The rest was the kernel (TCP, the socket layer, page allocation) and OpenSSL. The routing functions inside nginx added up like this:

| Function | Share of samples |
|---|---:|
| `ngx_http_complex_value` | 2.6 % |
| `ngx_http_get_indexed_variable` | 1.7 % |
| `ngx_hash_find_combined` | 1.2 % |
| `ngx_http_map_find` | 1.2 % |
| `pcre2_match_8` and `pcre2_jit_match_8` | 1.6 % |
| `ngx_http_regex_exec`, `ngx_regex_exec` | 1.0 % |
| script copy and `if` codes | 1.1 % |

That's about 10 % of the workers' samples, or roughly 5 % of the host's CPU. `pcre_jit` is on; `pcre2_match_8` is just the wrapper that calls the JIT code.

So removing every map and regex would gain a few percent at most. The previous release had already removed each of these constructs one at a time and measured them, and none moved throughput beyond the run-to-run spread. On this host a cached page is limited by TLS and TCP. I left the configuration as it is.
