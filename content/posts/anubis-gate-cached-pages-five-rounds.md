---
title: "Anubis gate on cached XenForo pages: three rounds were not enough"
date: 2026-12-09T11:30:00+08:00
description: "A three-round test put the optional Anubis gate 3.9 % behind on cached pages; five rounds put it 1.6 % ahead. The gate costs nothing measurable, and the first result was noise."
tags: ["anubis", "nginx", "xenforo", "benchmark"]
---

My setup script can put [Anubis](https://github.com/TecharoHQ/anubis) in front of a forum's uncached PHP pages. With the gate on, nginx sends every guest request through one internal redirect to a cache-only lookup before the page cache can answer. That costs something, and this cycle's first run seemed to measure it.

## Three rounds

`bench-anubis.sh` runs the same nginx, PHP and Anubis with the gate's nginx files present or removed: wrk over loopback HTTPS, 100 connections, 10 seconds, rounds in rotated order. The host was a Xeon E-2236 pinned at 3.6 GHz.

| Cached guest page | gate off | gate on |
|---|---:|---:|
| median of 3 | 38,972 | 37,469 (-3.9 %) |
| range | 38,218-39,416 | 37,276-38,519 |

The ranges overlap, so I ran it again with five rounds.

## Five rounds

| Tier | gate off | gate on |
|---|---:|---:|
| guest, cached page | 37,674 | 38,282 (+1.6 %) |
| guest, uncached page (exempt address) | 430 | 429 |
| pass holder, uncached page | 429 | 428 |

## Result

The gate costs nothing measurable on any tier. The -3.9 % was a three-round median that happened to fall low. When two arms' ranges overlap, add rounds before reading anything into the medians.
