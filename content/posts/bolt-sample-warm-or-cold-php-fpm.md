---
title: "BOLT on php-fpm: warm workers or a fresh restart make no difference"
date: 2026-12-09T11:25:00+08:00
description: "I tried sampling php-fpm for BOLT after three minutes of traffic instead of right after a restart. The two binaries came out within 1 % of each other on every XenForo page tier."
tags: ["php", "bolt", "llvm", "benchmark"]
---

My setup script optimizes php-fpm in two steps. First PGO builds PHP with a profile taken from a short crawl of the host's own sites. Then BOLT samples the running php-fpm for 60 seconds and rearranges the binary's code by how often each part runs.

The BOLT step restarts php-fpm before it samples. That means the first seconds of the sample come from workers that are still compiling scripts into OPcache and tracing for the JIT. I expected that to skew the layout, so I made the step wait until the workers had served traffic for three minutes, and then checked whether the wait was worth it.

## Cold sample against warm sample

I started from one PGO build of PHP 8.5.13 and made two BOLT binaries from it, both sampled under the same uncached XenForo traffic. The cold one was sampled right after the restart, the warm one after 180 seconds of traffic.

For each binary I swapped it in, restarted php-fpm and measured six page tiers with wrk over loopback HTTPS (100 connections), three rounds in rotated order. The host was a Xeon E-2236 pinned at 3.6 GHz.

| Tier | cold | warm |
|---|---:|---:|
| guest home (cached) | 143,929 | -1.1 % |
| guest thread (cached) | 105,262 | +0.6 % |
| guest home (uncached) | 413 | -0.5 % |
| guest thread (uncached) | 316 | +0.9 % |
| member home | 364 | -1.1 % |
| member thread | 241 | -0.8 % |

Nothing moved beyond the spread. PGO has already put the hot code in order, and a few seconds of warm-up are a small slice of a 60-second sample. The wait would have added three minutes to every optimization run and bought nothing, so I took it out again.
