---
title: "clang, PHP 8.4 and the zlib my PHP builds were missing"
date: 2026-11-23T22:20:00+08:00
description: "The last round of compiled PHP against the package: function alignment, clang and PHP 8.4. Only clang beat the package, by about 3 % on XenForo, and my earlier source builds turned out to be missing zlib."
tags: ["php", "php-fpm", "opcache", "jit", "clang", "gcc", "xenforo", "wordpress", "performance", "benchmark", "angie", "security"]
---

The last two posts asked whether a compiled PHP beats the distribution package, [first](/posts/is-a-compiled-php-faster/) with `-O3 -march=native` and [then](/posts/everything-on-lto-pgo-made-php-slower/) with LTO and PGO switched on. Both times the answer was no. A few CentminMod levers were still unmeasured, so this round tries function alignment on its own, clang instead of GCC, and PHP 8.4 against 8.5. Every module is compiled from source this time, igbinary included.

clang turned out to be the only build that ever beat the package, by about 3 % on XenForo member pages and nothing anywhere else. PHP 8.4 is slower than 8.5. And I found that my earlier source builds were missing zlib. That gap favoured the source builds in the earlier comparisons, so their conclusions still stand, but it needs explaining.

## The builds

| Arm | Compiler | Flags | PHP |
|---|---|---|---|
| Sury (the package) | Debian rules | `-O2`, generic | 8.5.13 |
| GCC + falign | GCC 15 | `-O3 -m64 -march=native -mtune=native -falign-functions=32 -fno-semantic-interposition` | 8.5.13 |
| GCC, no falign | GCC 15 | the same without `-falign-functions=32` | 8.5.13 |
| clang | clang | the GCC + falign flags | 8.5.13 |
| PHP 8.4 | GCC 15 | the GCC + falign flags | 8.4.28 |

`-falign-functions=32` is CentminMod's `GCC_FALIGN_FUNCTION=y`, and clang is its `CLANG_PHP=y`. None of the arms use LTO, which the last post measured as neutral.

Last time igbinary 3.2.16 wouldn't build against 8.5. 3.2.17RC1 does, so every arm has igbinary, redis 6.3.0 and imagick 3.8.1 built against its own tree, and nothing had to be downgraded for it. I measured 8.4 anyway, because I'd never compared the two versions on this stack.

## The source builds had no zlib

The first run of this matrix showed a "cached" WordPress page at 6,000 requests per second instead of 98,000 whenever a source build was serving. A cache hit can't be that slow, and chasing it led to the real problem: my source build script never passed `--with-zlib`.

On this stack PHP gzips WordPress and Chevereto pages itself (`zlib.output_compression`). The guest cache stores the compressed page, and a hit then costs Angie almost nothing. Without zlib, PHP sent an uncompressed page, the cache's encoding guard refused to store it, and every "hit" went back to PHP.

On the uncached tiers the same gap meant less work for PHP, because Angie did the compression on other cores. So in the two previous posts the WordPress and Chevereto rows for the source builds had a head start. They still didn't win, so those conclusions hold. XenForo was never affected, because Angie hands XenForo an empty `Accept-Encoding` and compresses member pages itself.

Every build in this post has `--with-zlib --with-sodium`. Before measuring, I checked that a guest page is stored and served from cache under a source build exactly as under the package: `[gzip] MISS`, then `[gzip] HIT`.

## Method

Same rig as before: a Xeon E-2236 (6 cores, 12 threads) running WordPress, XenForo (200 threads, 2,600 posts) and Chevereto behind Angie, with the clock pinned at 3.6 GHz. The CPU is power-limited, and an unpinned clock fakes differences. Loopback `wrk` runs 100 connections for 10 seconds per tier. There are 3 rounds, with the arms rotated forward and then backward, and the cache is emptied before each arm. I report medians and the min–max spread; anything under ~3 % or inside the spread is noise.

## Results

Median req/s, delta against the package:

| Tier | Sury | GCC + falign | GCC, no falign | **clang** | PHP 8.4 |
|---|---:|---:|---:|---:|---:|
| WordPress member home | 141 (141–141) | −0.7 % | −2.1 % | ±0 | −3.5 % |
| WordPress member post | 128 (127–129) | −5.5 % | −1.6 % | −0.8 % | −3.9 % |
| XenForo member home | 446 (444–449) | −4.9 % | −2.0 % | **+3.1 % (457–460)** | −2.9 % |
| XenForo member thread | 228 (227–229) | −1.3 % | −1.8 % | **+3.1 % (235–235)** | −3.1 % |
| Chevereto home (uncached) | 1,446 | −2.9 % | −3.5 % | ±0 | −4.3 % |
| Chevereto member explore | 463 | +0.2 % | +3.0 % | +0.6 % | −4.3 % |

clang's XenForo gain showed up in all three matrices I ran (+2.9 %, +3.3 %, +3.1 % on the home page, and +3.4 % and +3.1 % on the thread in two of them), and its spreads don't overlap the package's. It's the first source build in three posts to beat the package anywhere.

A CPU-only probe (15 runs per build, no web server, tracing JIT on) shows the same pattern:

| Section | Sury | GCC + falign | clang | PHP 8.4 |
|---|---:|---:|---:|---:|
| C builtins (json, preg, string, hash, sort) | 3.902 ms | 3.992 ms | 3.936 ms | 4.023 ms |
| Objects and methods | 0.687 ms | 0.699 ms | 0.690 ms | **0.844 ms** |
| JIT-compiled loops | 0.286 ms | 0.290 ms | 0.282 ms | 0.290 ms |

PHP 8.4 is 21 % slower on object and method work, which is exactly what a framework like XenForo spends its time on.

## What I'm keeping

* The distribution package stays. clang's 3 % on one application is real but small, and it doesn't pay for a compiler toolchain plus a manual rebuild for every PHP security release on every server.
* GCC `-O3 -march=native` loses 1–5 %, and function alignment isn't why: the build without it is no better.
* There's no speed reason to downgrade to 8.4. It's slower than 8.5 on every tier, and the one module that once needed it (igbinary) now builds on 8.5.

I'm done with this question unless the compilers or the JIT change. With the tracing JIT, the hot PHP code is generated at run time, so the C compiler only reaches the interpreter's helpers.

## Other fixes this cycle

Four reviewers audited both repositories, and an adversarial reviewer checked every finding; 9 of 16 findings survived. The ones worth knowing about:

* **A guest-cache leak on XenForo front proxies.** An earlier release made every FastCGI guest cache refuse requests with cookies it doesn't know, but the reverse-proxy cache was missed. A member page fetched with an SSO or add-on login cookie could be stored and served to every guest for five minutes. It's fixed, with a test that every `proxy_cache` gate in the tree carries the rule.
* **HTTP/3 and unknown names.** The catch-all server only listened over TCP, so the first site to turn on HTTP/3 became the default for every name over QUIC. The catch-all now owns the QUIC listener too. I checked it with OpenSSL 3.5's QUIC client: a real site serves its certificate and an unknown name gets none.
* **Compressed database dumps** (`.sql.zip`, `.sql.xz`, `.sql.zst` and friends) are now denied at any depth, not only `.sql` and `.sql.gz`.
* **A PHP upgrade interrupted halfway no longer leaves a server without PHP.** I tested it by sending `kill -TERM` in the middle of a real upgrade, and that turned up a second bug. The rollback "succeeded", but every site answered 502. The reinstalled package had already started PHP-FPM on its stock socket, and `systemctl enable --now` doesn't restart a unit that's already running. The rollback now restarts PHP-FPM and checks that the right socket is listening.
* Automatic swap no longer switches the live swap file off before the new one exists. A MariaDB install that fails to restart restores its previous configuration. Two PHP versions running side by side now share the planned worker pool instead of each taking all of it.

In an A/B against the previous configuration, none of these moved a cached tier outside its spread.
