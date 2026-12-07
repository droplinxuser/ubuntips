---
title: "What compiling nginx's auth_request module in costs a server that never uses it"
date: 2026-12-08T05:30:00+08:00
description: "My setup script's nginx build gained the auth_request module for an opt-in Anubis gate, so every server rebuilds with it whether the gate is on or not. A/B of two otherwise identical nginx binaries on the Xeon test host: +0.9 % cached, +0.3 % uncached, a tie."
tags: ["nginx", "compiler", "performance", "benchmark", "xenforo"]
---

My [setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx on each server with only the modules it uses. Release 1.22.51 adds one: `auth_request`, which the new opt-in [Anubis gate for uncached PHP pages](/posts/anubis-back-for-uncached-php-pages-only/) needs to ask Anubis whether a pass cookie is valid. The gate is off by default, but the build recipe is the same for every server, so every server rebuilds nginx once with the module compiled in.

A module that's compiled in but unused should cost nothing. This A/B checks that claim instead of assuming it.

## The test

The test ran on the Xeon E-2236 test host (6 cores, 12 threads, clock pinned at 3.6 GHz) with XenForo 2.3.14 and 20,000 seeded users. Both nginx 1.31.10 binaries were built from the installed build tool with the same flags and libraries. The only difference was `--with-http_auth_request_module`. Neither got the BOLT pass, so layout optimization couldn't favour one arm. Each ran on the same configuration tree with the gate's include files removed. Five rounds of `wrk` (100 connections, 10 s, loopback HTTPS) alternated which binary went first.

| Tier | without req/s [min-max] | with req/s [min-max] | p99 without → with |
|---|---:|---:|---:|
| guest cached home (br/gzip) | 111,624 [110,783-112,790] | 112,675 (+0.9 %) [110,847-115,918] | 1.12 → 1.19 ms |
| guest uncached home | 397 [387-401] | 398 (+0.3 %) [388-403] | 274.8 → 270.3 ms |

A tie on both tiers. The ranges overlap almost completely, and the +0.9 % is the kind of difference five rounds can't separate from noise. I'm not claiming it as a gain.

## Why it's free

The module adds one handler to nginx's access phase. For each request, that handler reads the current location's `auth_request` setting, and when the location has none it returns straight away. That's a pointer load and a comparison next to the TLS, HTTP/2 and cache work every request already does. With the gate off, no location names `auth_request`, so that check is the module's whole cost.

The binary grew by 2,576 bytes (7,591,928 to 7,594,504), of which 2,823 bytes are code: about 0.04 %, and none of it runs on a server with the gate off.

## Result

Recipe 9 ships as the only nginx recipe; there's no separate build without the module. Turning the gate on later with `--optimize anubis=on` then needs no second rebuild.

Measured on Intel only. The module's per-request work doesn't depend on the CPU, but I haven't checked that on AMD.
