---
title: "Anubis is back, for uncached PHP pages only, and it costs nothing measurable"
date: 2026-12-08T05:25:00+08:00
description: "Release 1.22.51 of my setup script brings back the Anubis proof-of-work challenge as an opt-in gate inside nginx: it counts only the PHP pages nginx cannot serve from cache, challenges the 5th within a minute, and lets crawlers through by their published address ranges. Three bugs testing found, one cache that removed the only cost, and an A/B on the Xeon test host: every tier a tie."
tags: ["nginx", "anubis", "xenforo", "rate-limiting", "fastcgi-cache", "security", "performance", "benchmark"]
---

Two weeks ago I [deleted the Anubis bot filter](/posts/deleting-anubis-and-trimming-the-angie-maps/) from my [setup script](/posts/one-idempotent-script/). It sat in front of every site as an extra proxy hop and checked every request, cached or not. Release 1.22.51 brings it back in a much smaller role. It's off by default, and `--nginx anubis=on` or `--optimize anubis=on` enables it. It only ever looks at the one kind of request that's expensive to serve: **a PHP page nginx can't answer from its cache.**

Short version: **with the gate on, no tier lost throughput or p99.** Getting there took three bug fixes that only showed up under test, and one cache that removed the gate's single measurable cost.

## What it does

On a XenForo vhost, every request falls into one of three groups:

| Request | Counted | Challenged |
|---|---|---|
| static files, guest-cache hits, WebSockets, XenForo's `job.php` ping | never | never |
| loopback, search-engine crawlers by their published address ranges | never | never |
| any other uncached PHP request (cache miss, member page, POST) | 4 a minute per address, IPv6 per /64 | the 5th |

The 5th uncached page within a minute doesn't get a 429 error page. It gets Anubis's proof-of-work page in place of the page (status 429, `no-store`), at the same URL. The browser finds a SHA-256 nonce at difficulty 4, which takes well under a second on a phone, and Anubis sets a signed seven-day cookie. Then the page reloads. From then on, that visitor's uncached pages go through `auth_request`, which has Anubis check the cookie's signature. Members count like everyone else until they pass once.

Crawlers are recognised by address, never by User-Agent. The script fetches the ranges Google, Bing, Apple and DuckDuckGo publish, refreshes them daily and writes them into an nginx `geo` block. Anyone can claim to be Googlebot; nobody else gets to send from Google's address ranges.

Anubis itself is compiled on each server from my fork. The fork has the branding, the WebAssembly challenges, the unused storage backends and gRPC stripped out, and the gate's settings compiled in, so there's no policy file to get wrong. The build fetches a pinned commit with a SHA-256 check, picks `GOAMD64` v1-v3 from the CPU flags and builds static with a throwaway Go toolchain. It takes about 20 seconds. The unit listens only on a Unix socket and has no network access at all.

If Anubis stops, nginx serves every page without the check. A broken challenge server shouldn't take a forum down.

## Three bugs that only testing found

The configuration passed `nginx -t` and looked right on paper. A probe script with 25 scenarios, each run from its own IPv6 /64 on the test host's loopback, found three bugs.

**Every POST failed open.** The `auth_request` subrequest inherits the method and `Content-Length` of the request it checks, but not its body. Anubis saw a POST that promised a body, waited for it, and the check timed out. On a timeout the gate fails open, so no POST was ever challenged, and a forged cookie passed on any POST. The check location now sends `GET` with no body and an empty `Content-Length`. A CI guard keeps those three lines in place.

**Guest cache misses got the 502 page.** nginx has a latch I didn't know about. After it takes an `error_page` from a location where `recursive_error_pages` is off, it sets a flag on the request, and every later location then ignores its own `error_page` list. The gate chains several named locations through internal status codes. The first hop set the latch, so the last hop's handler never ran, and visitors got the generic error page. The location that starts the chain now sets `recursive_error_pages on`. That's another CI guard.

**A missing `.php` file counted against the visitor.** `limit_req` runs in nginx's preaccess phase, before `try_files` notices the file doesn't exist. A scanner's 404s counted as page views: the security probe got a challenge on its 5th 404 instead of the 404 limiter's answer. Missing scripts are now answered 404 before the counter.

There was also a warning, `could not build optimal variables_hash`, at every reload: the gate's maps pushed the variable count past 2048. `variables_hash_max_size` is now 4096, and CI fails if the warning comes back.

## The benchmark

The Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz) runs XenForo 2.3.14 with 20,000 seeded users. Both arms used the same nginx, PHP and running Anubis; only the gate's include files were present (on) or removed (off). Each tier ran five interleaved rounds of `wrk` with 100 connections for 10 s over loopback HTTPS. Loopback is exempt from the counter, so the uncached tiers measure the gate's maps and `limit_req` without ever triggering a challenge.

The first run found the gate's one real cost. A visitor holding a pass cookie sends each uncached page through an `auth_request` to Anubis, which verifies an ed25519 signature every time. That tier lost **3.1 %** (459 to 445 req/s, p99 231 to 238 ms, unpinned clock). Anubis answered the check alone at 27,990 per second.

The fix is a small `proxy_cache` on the check location. It's keyed by the cookie value and the client's address, keeps Anubis's 200 for five minutes, and never stores anything else. A forged or replayed cookie therefore always reaches Anubis, and a request without a cookie never touches the cache. The check went from 27,990/s to 110,834/s (unpinned), and the pass-holder tier stopped trailing:

| Tier | gate off req/s [min-max] | gate on req/s [min-max] | p99 off → on |
|---|---:|---:|---:|
| guest cached home | 31,172 [30,019-31,455] | 32,011 (+2.7 %) [31,128-32,777] | 4.33 → 3.68 ms |
| guest uncached home | 401 [397-401] | 400 (-0.2 %) [397-401] | 263.7 → 263.7 ms |
| pass holder, uncached | 401 [398-402] | 399 (-0.5 %) [395-403] | 263.3 → 263.5 ms |
| the check itself (cached verdict) | — | 91,791 [91,660-91,884] | 1.81 ms |

Every tier is a tie, because each arm's range overlaps the other's. The cached home page is served before the gate is even consulted, so its +2.7 % is noise, not a gain I can claim. (That tier sent no `Accept-Encoding`, so each request carried the full 107 KB page and TLS bytes set the pace; both arms had the same handicap.)

My rule is that no tier may lose beyond noise, and the gate on, cache included, passes. The verdict cache is part of the gate, not an option: it removed a 3 % loss on the one tier the gate touches.

Memory under a challenge flood stayed small. I sent 10,000 requests from 500 different /64 networks, 64 at a time, and 7,860 of them got the challenge. Anubis's cgroup peaked at 28.4 MiB, with a ceiling of 512 MiB on this machine. Anubis keeps one live challenge per network, so its store grows with the number of attackers, not the number of requests. (137 of those requests got Anubis's own 403 instead of the challenge. That's an upstream heuristic: it rejects 1 in 64 challenge requests from clients that don't accept gzip, which no real browser is.)

## The other small changes

- The fork now treats an IPv6 client as its /64, the same unit nginx counts. A pass survives privacy-address rotation, and a /64 gets one live challenge, not one per address.
- The proxy timeouts to Anubis went from 5 s to 2 s. With Anubis stopped, pages are served in about 20 ms.
- The crawler-list parser accepted `2001:::1/64`: a later regex match reset the captures before they were checked. That's fixed, with unit cases.

## What wasn't measured

This was Intel only; I have no AMD machine for this project right now. The challenge's client-side cost depends on the visitor's device, not the server, and wasn't benchmarked. Turning the gate on also needs nginx with `auth_request` compiled in. That rebuild got [its own A/B](/posts/nginx-auth-request-module-cost/).
