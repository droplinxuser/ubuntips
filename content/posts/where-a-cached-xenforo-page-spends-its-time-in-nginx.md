---
title: "Where a cached XenForo page spends its time in nginx"
date: 2026-12-08T14:00:00+08:00
description: "I removed every map, regex location and try_files step from the guest-cache path one at a time and measured each on the Xeon test host. None cost more than the run-to-run noise, and a cache hit is already as fast as a static file of the same size."
tags: ["nginx", "xenforo", "cache", "performance", "benchmark"]
---

My [setup script](/posts/nginx-from-source-and-no-packages/) serves XenForo guests from nginx's FastCGI cache. Before a cached page goes out, nginx works through a chain of rules: a security regex location, `try_files`, half a dozen `map` blocks that decide whether the request may use the cache, a tracking-parameter cleaner for the cache key, and an `error_page 418` hop into the cache location. Each was added for a reason, and each costs something. The question for this cycle was how much, and whether any of them is the slow step.

## The odd gap

The baseline already showed something worth explaining. On the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz, loopback `wrk` with 100 connections), the cached home page served about 141,000 requests a second and the cached thread page about 106,600. That's 25 % fewer for a page that's barely bigger: 16.4 KB of gzip against 15.0 KB.

A `perf` profile of the nginx workers showed the thread page spending about twice as long per request in `ngx_http_map_find` and in PCRE's JIT code. The thread URL is around 100 characters long and the home URL is one, so every regex in a `map` has more text to scan. That made the maps the obvious suspect.

## Taking it apart

To test the suspicion I ran an ablation. Each variant removed exactly one construct from the live configuration, then nginx was reloaded and both cached pages were measured. Three rounds rotated the order, with 8-second runs:

| Variant | thread (cached) | home (cached) |
|---|---:|---:|
| as shipped | 106,625 | 141,275 |
| no no-cache URI regex | 107,918 | 141,963 |
| no encoded-path regexes | 104,525 | 142,883 |
| no security regex location | 105,568 | 142,640 |
| no dot-segment regex | 107,060 | 141,612 |
| `try_files` without the directory check | 107,034 | 140,909 |
| no tracking-parameter regex | 108,406 | 140,670 |

None of them moves either page beyond the spread between rounds. The biggest change is 1.7 %, and its direction isn't consistent. The profile was right that the long URL costs more regex time. It was wrong to suggest that time mattered: it's a small slice of a request that's mostly TLS, TCP and copying bytes.

## The real ceiling

The upper bound for a cached page is a static file of the same size served from the same site, which has no maps, no cache lookup and no PHP hop. So I saved both cached responses to disk as files and measured them the same way:

| Bytes | static file | cache hit |
|---|---:|---:|
| 16.4 KB (thread page) | 108,163 / 107,906 | 108,278 / 105,677 |
| 15.0 KB (home page) | 135,507 / 135,960 | 141,943 / 141,819 |

A cache hit is as fast as a static file of the same size. The home page's cache hit is even a little faster than the static file, probably because the static location sends more headers (expiry, ETag, ranges). So nothing is left to win in nginx's routing on this path.

The 25 % gap between the two pages comes from size. TLS sends records of at most 16 KB, so the thread page's 16.4 KB body needs a second record and more packets, while the home page fits in one. XenForo already compresses its output at gzip level 9 (16,427 bytes; `gzip -9` makes 16,266), so the stored page can't get much smaller either.

## Result

Nothing changed on the cached path this cycle, and that was a deliberate outcome. The maps and regexes stay: they cost less than the noise, and each one closes a hole. If cached throughput needs to grow, it has to come from sending fewer bytes or doing cheaper TLS, not from rewriting the rules.

Measured on Intel only.
