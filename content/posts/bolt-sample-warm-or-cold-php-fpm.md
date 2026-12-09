---
title: "BOLT on php-fpm: warm workers or a fresh restart make no difference"
date: 2026-12-09T11:25:00+08:00
description: "Profiling php-fpm for BOLT right after a restart, or after three minutes of traffic, produced binaries within 1 % of each other on every XenForo page tier."
tags: ["php", "bolt", "llvm", "benchmark"]
---

My setup script optimizes php-fpm in two steps. PGO first builds PHP with a profile from a short crawl of the host's own sites. BOLT then samples the running php-fpm for 60 seconds and rearranges the binary's code by how often each part runs. The BOLT step restarts php-fpm before it samples, so the first seconds of the sample come from workers that are still compiling scripts into OPcache and tracing for the JIT. I expected that to skew the layout, so I made the step wait until the workers had served for three minutes.

## The test

From the same PGO build of PHP 8.5.13 I made two BOLT binaries, each under the same uncached XenForo traffic:

- **cold:** sampled right after the restart;
- **warm:** sampled after 180 seconds of traffic.

Each binary was swapped in, php-fpm restarted, and six page tiers measured with wrk over loopback HTTPS (100 connections), three rounds in rotated order. The host was a Xeon E-2236 pinned at 3.6 GHz.

| Tier | cold | warm |
|---|---:|---:|
| guest home (cached) | 143,929 | -1.1 % |
| guest thread (cached) | 105,262 | +0.6 % |
| guest home (uncached) | 413 | -0.5 % |
| guest thread (uncached) | 316 | +0.9 % |
| member home | 364 | -1.1 % |
| member thread | 241 | -0.8 % |

## Result

No difference beyond the spread. PGO has already laid out the hot code, and the few seconds of warm-up are a small part of a 60-second sample. The wait would have added three minutes to every optimization run for nothing, so it was taken out again.
