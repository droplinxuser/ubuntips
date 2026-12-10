---
title: "PHP's huge_code_pages was compiled out of every PGO build"
date: 2026-12-10T18:05:00+08:00
description: "A compiler warning during PHP's configure step quietly disabled opcache.huge_code_pages in every profile-guided php-fpm my setup script built. Fixed, it gives 3-4.7 % on an AMD EPYC and nothing on a Xeon, where BOLT moved the hot code out of the remapped segment."
tags: ["php", "pgo", "bolt", "xenforo", "benchmark"]
---

`opcache.huge_code_pages=1` asks PHP to copy its own machine code onto 2 MB pages at startup, so the CPU needs far fewer TLB entries to run it. My setup script has always switched it on. This cycle I found that it had done nothing in any [profile-guided](/posts/php-pgo-on-by-default/) php-fpm the script had built.

## What went wrong

The clue was one line in php-fpm's startup output: "opcache.huge_code_pages has no affect as huge page is not supported". The CLI binary had the `.remap_stub` section that PHP needs; the PGO php-fpm didn't.

The cause was in `configure`. A profile-use build passes the training profile to every compiler call, including the tiny test programs `configure` compiles to probe for features. clang warns about each of them ("function control flow change detected (hash mismatch) main") because the profile doesn't match. PHP's probes for `__attribute__((aligned))`, `ifunc` and `target` treat any output on stderr as "not supported". So `HAVE_ATTRIBUTE_ALIGNED` was never defined, and the remap code was compiled out.

The fix in 1.22.60 is three parts:

* `-Wno-backend-plugin` in the profile-use flags, so the probes see a clean compile;
* the build stops if `php_config.h` lacks `HAVE_ATTRIBUTE_ALIGNED`, so this can't come back silently;
* a new build recipe number, which makes every host rebuild its PHP on the next `--optimize` or retune.

After the rebuild, php-fpm's text sits on a 16 MB huge-page mapping and the warning is gone.

The fix also turned up a rollout bug. 1.22.60's start check now refuses to start php-fpm when it prints a warning, and the old binaries print exactly this warning. A server that restarted php-fpm before its rebuild would have left it down. The check ignores that one line now, and the release has tests for it.

## Does it help?

XenForo 2.3, PHP 8.5 with PGO, loopback `wrk`. On an AMD EPYC 7401P, six rounds in rotated order, req/s:

| Tier | huge_code_pages off | on |
|---|---:|---:|
| guest home (uncached) | 305.1 [302.4-306.6] | 314.6 (+3.1 %) |
| guest thread (uncached) | 284.1 [282.9-286.4] | 296.4 (+4.3 %) |
| member home | 270.1 [266.9-271.3] | 278.3 (+3.0 %) |
| member thread | 219.0 [217.7-219.5] | 229.2 (+4.7 %) |

Every tier gains 3-4.7 %, with ranges that don't overlap.

On the Xeon E-2236 it makes no difference (all four tiers within 0.3 %). The Xeon's php-fpm is also optimized with [BOLT](/posts/bolt-pgo-or-both-for-php-on-a-xeon/), which moves the hot functions into a new 7.6 MB code segment at the end of the binary. PHP only remaps the first executable segment, the original `.text`, so the code that actually runs stays on 4 KB pages. The AMD host has no LBR, so [BOLT can't run there](/posts/pgo-where-bolt-cannot-run-amd-zen-1/), and the hot code is in the segment that gets remapped.

Remapping BOLT's segment too would need a change to PHP itself. That's on my list.
