---
title: "Anubis 1.29.0-pre1 behind nginx: still free for visitors who passed"
date: 2026-12-08T19:45:00+08:00
description: "Re-testing the optional Anubis gate for uncached XenForo pages on the 1.29.0-pre1 pre-release: 29 behaviour probes pass, and a visitor with a pass cookie gets 410 requests a second with the gate against 406 without."
tags: ["anubis", "nginx", "xenforo", "security", "benchmark"]
---

My setup script can put [Anubis](https://github.com/TecharoHQ/anubis) in front of the uncached PHP pages of a XenForo forum. An address that requests too many uncached pages in a minute gets a proof-of-work challenge, and a solved challenge gives a cookie that nginx checks with one `auth_request` per page. The script builds Anubis from a fork that removes what the gate doesn't use. That fork has moved to upstream 1.29.0-pre1, so I re-tested the gate.

## What changed upstream

1.29.0-pre1 is a pre-release. The change that matters here relaxes how a pass is bound to its challenge (upstream #2165). A pass is no longer refused because the rule, algorithm or difficulty it was issued under has changed since. The gate has one rule, so a visitor sees no difference. The merge also makes a failed translation soft instead of an error.

## Behaviour

`anubis-probe.sh` runs 29 checks, each from its own IPv6 /64 on loopback so the per-address counter starts empty. All 29 passed:

- cached pages and static files are never counted;
- the fifth uncached page in a minute gets the challenge;
- a solved challenge lets the next pages through, and the cookie works only from its /64;
- with Anubis stopped, the gate fails open and then hits its own limit.

## Speed

`bench-anubis.sh` ran the same nginx, PHP and Anubis with the gate's nginx includes present or removed, three rounds in rotated order. The host was a Xeon E-2236 (clock pinned at 3.6 GHz), using wrk over loopback HTTPS with 100 connections:

| Tier | gate off | gate on |
|---|---:|---:|
| guest, cached page | 36,630 | 38,107 |
| guest, uncached page (exempt address) | 408 | 408 |
| pass holder, uncached page | 406 | 410 |

The pass-holder row is the one that pays for the gate: one subrequest to Anubis per page. It is within noise of the gate being off.

## Result

The script now builds 1.29.0-pre1. It is a pre-release, and the relaxed binding is the reason to know which version you run.
