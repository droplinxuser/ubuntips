---
title: "Anubis is back, for uncached PHP pages only"
date: 2026-12-08T05:25:00+08:00
description: "Release 1.22.51 brings back the Anubis proof-of-work challenge as an opt-in nginx gate that only counts PHP pages nginx can't serve from cache. On the Xeon test host every tier came out a tie with the gate on."
tags: ["nginx", "anubis", "xenforo", "rate-limiting", "fastcgi-cache", "security", "performance", "benchmark"]
---

Two weeks ago I [deleted the Anubis bot filter](/posts/deleting-anubis-and-trimming-the-angie-maps/) from my [setup script](/posts/one-idempotent-script/). It sat in front of every site as an extra proxy hop and checked every request, cached or not. Release 1.22.51 brings it back with a much smaller job. It's off by default; `--nginx anubis=on` or `--optimize anubis=on` turns it on. It only looks at the one kind of request that's expensive to serve, a PHP page nginx can't answer from its cache.

With the gate on, no tier lost throughput or p99. Getting there took three bug fixes that only turned up under test, plus one cache that removed the gate's only measurable cost.

## How the gate sorts requests

On a XenForo vhost, every request lands in one of three groups:

| Request | Counted | Challenged |
|---|---|---|
| static files, guest-cache hits, WebSockets, XenForo's `job.php` ping | never | never |
| loopback, search-engine crawlers by their published address ranges | never | never |
| any other uncached PHP request (cache miss, member page, POST) | 4 a minute per address, IPv6 per /64 | the 5th |

The 5th uncached page within a minute doesn't get a 429 error page. It gets Anubis's proof-of-work page instead (status 429, `no-store`), at the same URL. The browser finds a SHA-256 nonce at difficulty 4, which takes well under a second on a phone. Anubis sets a signed seven-day cookie and the page reloads. After that, the visitor's uncached pages go through `auth_request`, where Anubis checks the cookie's signature. Members are counted like everyone else until they've passed once.

Crawlers are recognised by address, never by User-Agent. The script fetches the ranges Google, Bing, Apple and DuckDuckGo publish, refreshes them daily and writes them into an nginx `geo` block. Anyone can put Googlebot in a header, but sending from Google's address ranges is a different matter.

Anubis is compiled on each server from my fork. I stripped the branding, the WebAssembly challenges, the unused storage backends and gRPC out of it, and compiled the gate's settings in, so there's no policy file to get wrong. The build fetches a pinned commit with a SHA-256 check, picks `GOAMD64` v1-v3 from the CPU flags and builds a static binary with a throwaway Go toolchain. That takes about 20 seconds. The unit listens only on a Unix socket and has no network access.

If Anubis stops, nginx serves every page without the check. I don't want a broken challenge server to take a forum down.

## Three bugs that only testing found

The configuration passed `nginx -t` and looked right on paper. Then I wrote a probe script with 25 scenarios, each run from its own IPv6 /64 on the test host's loopback, and it found three bugs.

**Every POST failed open.** The `auth_request` subrequest inherits the method and `Content-Length` of the request it checks, but not the body. Anubis saw a POST that promised a body, waited for it, and the check timed out. The gate fails open on a timeout, so no POST was ever challenged and a forged cookie passed on any POST. The check location now sends `GET` with no body and an empty `Content-Length`, and a CI guard keeps those three lines in place.

**Guest cache misses got the 502 page.** nginx has a latch I didn't know about. Once it takes an `error_page` from a location where `recursive_error_pages` is off, it flags the request, and every later location ignores its own `error_page` list. The gate chains several named locations through internal status codes. The first hop set the latch, the last hop's handler never ran, and visitors got the generic error page. The location that starts the chain now sets `recursive_error_pages on`, with another CI guard.

**A missing `.php` file counted against the visitor.** `limit_req` runs in nginx's preaccess phase, before `try_files` notices the file isn't there. So a scanner's 404s counted as page views, and the security probe got a challenge on its 5th 404 instead of the 404 limiter's answer. Missing scripts now get their 404 before the counter.

Every reload also printed `could not build optimal variables_hash`, because the gate's maps pushed the variable count past 2048. `variables_hash_max_size` is now 4096, and CI fails if the warning comes back.

## Benchmarking it on the Xeon

The test host is a Xeon E-2236 (6 cores, 12 threads, clock pinned at 3.6 GHz) running XenForo 2.3.14 with 20,000 seeded users. Both arms used the same nginx, PHP and running Anubis; the only difference was whether the gate's include files were present (on) or removed (off). Each tier ran five interleaved rounds of `wrk` with 100 connections for 10 s over loopback HTTPS. Loopback is exempt from the counter, so the uncached tiers measure the gate's maps and `limit_req` without ever triggering a challenge.

The first run found the one real cost. A visitor with a pass cookie sends each uncached page through an `auth_request` to Anubis, which verifies an ed25519 signature every time. That tier lost 3.1 % (459 to 445 req/s, p99 231 to 238 ms, unpinned clock). On its own, Anubis answered the check at 27,990 per second.

I fixed that with a small `proxy_cache` on the check location. It's keyed by the cookie value and the client's address, keeps Anubis's 200 for five minutes and never stores anything else. A forged or replayed cookie always reaches Anubis, and a request without a cookie never touches the cache. The check went from 27,990/s to 110,834/s (unpinned), and the pass-holder tier stopped trailing:

| Tier | gate off req/s [min-max] | gate on req/s [min-max] | p99 off → on |
|---|---:|---:|---:|
| guest cached home | 31,172 [30,019-31,455] | 32,011 (+2.7 %) [31,128-32,777] | 4.33 → 3.68 ms |
| guest uncached home | 401 [397-401] | 400 (-0.2 %) [397-401] | 263.7 → 263.7 ms |
| pass holder, uncached | 401 [398-402] | 399 (-0.5 %) [395-403] | 263.3 → 263.5 ms |
| the check itself (cached verdict) | — | 91,791 [91,660-91,884] | 1.81 ms |

Each arm's range overlaps the other's on every tier, so they're all ties. The cached home page is served before the gate is even consulted, which means its +2.7 % is noise and I'm not counting it as a gain. (That tier sent no `Accept-Encoding`, so every request carried the full 107 KB page and TLS bytes set the pace. Both arms had the same handicap.)

My rule is that no tier may lose beyond noise, and the gate, with its cache, passes. I made the verdict cache part of the gate rather than an option, since it's what removed the 3 % loss on the one tier the gate touches.

Memory under a challenge flood stayed small. I sent 10,000 requests from 500 different /64 networks, 64 at a time, and 7,860 got the challenge. Anubis's cgroup peaked at 28.4 MiB against a 512 MiB ceiling on this machine. Anubis keeps one live challenge per network, so its store grows with the number of attackers rather than the number of requests. 137 of those requests got Anubis's own 403 instead of the challenge. That's an upstream heuristic: it rejects 1 in 64 challenge requests from clients that don't accept gzip, and no real browser is one of those.

## Smaller changes in the same release

- The fork now treats an IPv6 client as its /64, the same unit nginx counts. A pass survives privacy-address rotation, and a /64 gets one live challenge instead of one per address.
- The proxy timeouts to Anubis dropped from 5 s to 2 s. With Anubis stopped, pages are served in about 20 ms.
- The crawler-list parser accepted `2001:::1/64`, because a later regex match reset the captures before they were checked. Fixed, with unit cases.

## What I didn't measure

This was Intel only; I don't have an AMD machine for this project right now. The challenge's cost on the client depends on the visitor's device, not the server, and I didn't benchmark it. Turning the gate on also needs nginx built with `auth_request`, and that rebuild got [its own A/B](/posts/nginx-auth-request-module-cost/).
