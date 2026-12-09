---
title: "Re-testing the Anubis gate on 1.29.0-pre1"
date: 2026-12-08T19:45:00+08:00
description: "The optional Anubis gate for uncached XenForo pages, re-tested on the 1.29.0-pre1 pre-release. All 29 behaviour probes pass, and visitors who already passed the challenge see no slowdown."
tags: ["anubis", "nginx", "xenforo", "security", "benchmark"]
---

My setup script can put [Anubis](https://github.com/TecharoHQ/anubis) in front of the uncached PHP pages of a XenForo forum. If an address asks for too many uncached pages in a minute, it gets a proof-of-work challenge. Solving it gives a cookie, and nginx checks that cookie with one `auth_request` per page. The script builds Anubis from a fork that strips out what the gate doesn't use, and that fork has now moved to upstream 1.29.0-pre1, so I ran the tests again.

The upstream change that matters here is #2165, which relaxes how a pass is tied to its challenge. A pass is no longer rejected just because the rule, algorithm or difficulty it was issued under has changed since. The gate only has one rule, so visitors won't notice. The same merge also turns a failed translation into a soft failure instead of an error.

## Behaviour probes

`anubis-probe.sh` runs 29 checks. Each comes from its own IPv6 /64 on loopback, so the per-address counter starts at zero every time. All 29 passed. They cover:

- cached pages and static files never being counted;
- the challenge appearing on the fifth uncached page in a minute;
- a solved challenge letting the next pages through, with the cookie only valid from its own /64;
- the gate failing open when Anubis is stopped, and then hitting its own limit.

## Speed

`bench-anubis.sh` runs the same nginx, PHP and Anubis with the gate's nginx includes either present or removed, three rounds in rotated order. Host: Xeon E-2236 with the clock pinned at 3.6 GHz, wrk over loopback HTTPS, 100 connections. Requests per second:

| Tier | gate off | gate on |
|---|---:|---:|
| guest, cached page | 36,630 | 38,107 |
| guest, uncached page (exempt address) | 408 | 408 |
| pass holder, uncached page | 406 | 410 |

The pass-holder row is where the gate actually costs something, one subrequest to Anubis per page. It came out within noise of having the gate off.

So the script now builds 1.29.0-pre1. Since it's a pre-release and the pass binding changed, it's worth knowing which version you're running.
