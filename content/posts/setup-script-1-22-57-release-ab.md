---
title: "Setup script 1.22.57: rate-limiting GET searches, measured"
date: 2026-12-09T11:40:00+08:00
description: "1.22.57 rate-limits XenForo searches sent as a GET and keeps src/ and internal_data/ private when the forum lives below the web root. An A/B of the old and new nginx tree shows no page tier slower."
tags: ["nginx", "xenforo", "security", "benchmark"]
---

Two nginx changes ship in my setup script's 1.22.57 (nginx tree 1.7.15), along with fixes to how the script installs and upgrades things.

## What changed

- **GET searches are limited.** XenForo also runs a search when one arrives as a GET: `/search/search?keywords=...`, `/search/member` and `/search/N/older`. Only the POST form was rate-limited, so anyone could run searches as fast as they could send links. The three routes now share a new limit: 20 a minute per address after a burst of 10, loopback exempt, IPv6 counted per /64. Result pages (`/search/N/`) stay unlimited.
- **Private folders below the web root stay private.** The rules that hide XenForo's `src/` and `internal_data/` matched them only at the document root. A forum installed in `/forum/` served `/forum/src/vendor/composer/installed.json` as a plain file. They now match at any depth; `src/` is matched by its `XF/`, `addons/` and `vendor/` folders, so an add-on's `js/.../src/x.js` is still served.

## The A/B

The two nginx files that run on every request moved to a regex with two more alternatives and a nested search location, so I measured old against new. Same binaries, a Xeon E-2236 pinned at 3.6 GHz, wrk over loopback HTTPS with 100 connections, three rounds in rotated order:

| Tier | 1.7.14 | 1.7.15 |
|---|---:|---:|
| guest home (cached) | 144,921 | 143,893 (-0.7 %) |
| guest thread (cached) | 103,495 | 106,555 (+3.0 %) |
| guest home (uncached) | 412 | 413 (+0.2 %) |
| guest thread (uncached) | 316 | 316 (0.0 %) |
| member home | 360 | 359 (-0.3 %) |
| member thread | 241 | 242 (+0.4 %) |

nginx used 0.052 ms of CPU per cached page in both arms.

## Result

No tier is slower beyond the spread between rounds. The security probes confirm the new behaviour: the 12th GET search from one address gets a 429, and `/forum/src/` and `/forum/internal_data/` answer 403.
