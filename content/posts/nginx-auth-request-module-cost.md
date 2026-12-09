---
title: "What nginx's auth_request module costs when nothing uses it"
date: 2026-12-08T05:30:00+08:00
description: "My setup script's nginx build now includes auth_request for an opt-in Anubis gate, so every server gets it. On the Xeon test host the two builds tied: +0.9 % cached, +0.3 % uncached."
tags: ["nginx", "compiler", "performance", "benchmark", "xenforo"]
---

My [setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx on each server with only the modules that server uses. Release 1.22.51 adds one: `auth_request`, which the new opt-in [Anubis gate for uncached PHP pages](/posts/anubis-back-for-uncached-php-pages-only/) needs so it can ask Anubis whether a pass cookie is valid. The gate is off by default, but every server uses the same build recipe, so every server rebuilds nginx once with the module compiled in.

A module that's compiled in and never used should cost nothing. I measured it anyway.

## The test

I used the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz) with XenForo 2.3.14 and 20,000 seeded users. Both nginx 1.31.10 binaries came from the installed build tool with the same flags and libraries; the only difference was `--with-http_auth_request_module`. Neither got the BOLT pass, so code layout couldn't favour one of them. Both ran on the same configuration tree with the gate's include files removed, and five rounds of `wrk` (100 connections, 10 s, loopback HTTPS) alternated which binary went first.

| Tier | without req/s [min-max] | with req/s [min-max] | p99 without → with |
|---|---:|---:|---:|
| guest cached home (br/gzip) | 111,624 [110,783-112,790] | 112,675 (+0.9 %) [110,847-115,918] | 1.12 → 1.19 ms |
| guest uncached home | 397 [387-401] | 398 (+0.3 %) [388-403] | 274.8 → 270.3 ms |

That's a tie on both tiers. The ranges overlap almost completely, and five rounds can't tell +0.9 % apart from noise, so I'm not counting it as a gain.

## Why it costs nothing

The module adds one handler to nginx's access phase. On each request the handler reads the current location's `auth_request` setting and returns straight away if there isn't one. That's a pointer load and a comparison, next to the TLS, HTTP/2 and cache work every request already does. With the gate off no location names `auth_request`, so that check is all the module ever does.

The binary grew by 2,576 bytes (7,591,928 to 7,594,504), of which 2,823 bytes are code. That's about 0.04 %, and none of it runs while the gate is off.

## What ships

Recipe 9 is the only nginx recipe; there's no separate build without the module. Turning the gate on later with `--optimize anubis=on` doesn't need a second rebuild.

I only measured this on Intel. The module's per-request work doesn't depend on the CPU, but I haven't checked it on AMD.
