---
title: "LTO, PGO and -march=native made PHP 8.5 slower"
date: 2026-11-23T19:30:00+08:00
description: "I turned on every CentminMod compiler option, added LTO and PGO trained on real XenForo traffic, and built every module from source. The result was 5 to 10 % slower than the distribution package."
tags: ["php", "php-fpm", "opcache", "jit", "pgo", "lto", "xenforo", "performance", "benchmark", "compiler"]
---

The [last post](/posts/is-a-compiled-php-faster/) compared Sury, Ubuntu's archive and a source build with `-O3 -march=native`, and found no difference: the tracing JIT generates the hot code at run time, so the C compiler barely matters. The fair follow-up is to ask what happens if you turn on everything. LTO, profile-guided optimisation, function alignment, the interposition and PLT switches, and every module compiled from source against the new tree.

So I tried it, and the more I enabled, the slower it got. LTO alone was neutral. PGO, alone or with LTO, cost 5–10 % on the application tiers and 18–25 % on a CPU-only probe.

## The flags

| Flag | Why it is there |
|---|---|
| `-O3 -m64 -march=native -mtune=native` | CentminMod's Intel path (`MARCH_TARGETNATIVE=y`) |
| `-falign-functions=32` | CentminMod's `GCC_FALIGN_FUNCTION=y` |
| `-fno-semantic-interposition` | let the optimiser assume no symbol interposition, so it can inline across the binary |
| `-flto -fno-fat-lto-objects -fuse-linker-plugin` | CentminMod's `PHP_LTO=y` shape, with bfd instead of gold |
| `-fprofile-generate` → train → `-fprofile-use` | CentminMod's `PHP_PGO=y`, but trained on real XenForo and WordPress traffic instead of phpbench |
| `--disable-gcc-global-regs` | PHP's own switch for LTO builds |

The module set is XenForo's, compiled into the binary: mysqli, gd (jpeg, freetype, webp), curl, mbstring, xml/dom/simplexml, zip, gmp, exif, bcmath, sockets, and OPcache with the JIT. I also built redis 6.3.0 and imagick 3.8.1 from PECL sources with the new tree's `phpize`, so the extensions weren't borrowed from the distribution either. The shared libraries they depend on (libgd, libcurl, libxml2) stay system packages, which is what "source compiled PHP" means in practice.

One module wouldn't build. igbinary 3.2.16 still includes `ext/standard/php_smart_string.h`, which PHP 8.5 removed. Redis 6.3.0 detects that and builds without it, and XenForo's core Redis provider uses PHP's serializer, so the application doesn't notice.

## Training the profile

PGO has two stages, and the training has to match what you measure. I built an instrumented `php-fpm`, put it behind the same Angie vhosts, and drove the real applications through it:

| Training run | Load | Requests/s |
|---|---|---:|
| XenForo member thread | 12 connections, 30 s | 144 |
| XenForo member home | 12 connections, 20 s | 258 |
| WordPress member home | 12 connections, 15 s | 94 |
| WordPress member post | 12 connections, 15 s | 93 |
| C-builtin probe | 12 connections, 10 s | 1,053 |

That produced 779 `.gcda` files. The rebuild with `-fprofile-use` reported zero missing profiles, so every object really was optimised with data. Then I switched the arm in and benchmarked it exactly like the others: clock pinned at 3.6 GHz, 3 rounds, arms rotated, 100 connections, 10 s per tier.

## Numbers

Sury is the package every host runs today (8.5.13). "LTO" adds LTO and the alignment and interposition flags to the previous post's `-O3 -march=native` build, which had measured flat on all four tiers. "LTO+PGO" adds the two-stage profile, and "PGO" is the same without LTO. Each arm is its own 3-round run against Sury on the same host and clock; medians, with the spread in parentheses.

| Tier | Sury | + LTO | + LTO + PGO | + PGO only |
|---|---:|---:|---:|---:|
| XenForo member thread | 246 (244–247) | 236 (219–246) | 213 (211–221) | 230 (213–231) |
| XenForo member home | 419 (408–422) | 393 (365–421) | 359 (359–385) | 398 (368–399) |
| WordPress member home | 141 (129–142) | 140 (137–140) | 131 (130–131) | 133 (133–133) |
| WordPress member post | 138 (127–139) | 138 (128–139) | 131 (121–131) | 131 (121–131) |

The absolute Sury numbers move a little between runs because the host restarts PHP between arms, so compare each row against its own Sury column rather than across rows.

Against Sury, LTO is a wash (−0.7 % to +0.0 %). LTO + PGO is −9.7 % on the XenForo thread, −9.1 % on the home page, −3.0 % on WordPress home and flat on WordPress post. PGO alone is −6.5 %, −5.0 %, −5.7 % and −5.1 %. On the XenForo tiers the spreads don't overlap. On WordPress the PGO spreads are so tight that the median drop is still a real signal.

The clearest evidence is the CPU-only probe, run 15 times per arm with no web server involved:

| Build | JIT | C builtins | Userland loops | Objects |
|---|---|---:|---:|---:|
| Sury | tracing | 3.014 ms | 0.216 ms | 0.523 ms |
| LTO + PGO | tracing | 3.589 ms (+19 %) | 0.226 ms (+5 %) | 0.538 ms (+3 %) |
| Sury | off | 2.537 ms | 0.125 ms | 0.047 ms |
| LTO + PGO | off | 3.160 ms (+25 %) | 0.135 ms (+8 %) | 0.055 ms (+17 %) |

The table shows the minimum of 15 runs; the medians agree within 1 %. The everything-on binary is slower even with the JIT off, which is exactly the interpreter PGO is supposed to improve. So it isn't a JIT artefact. The generated code is worse for this workload.

## Why PGO might make it slower

I can point at three likely causes and one I can't rule out:

1. The profile comes from an instrumented binary. Instrumentation adds counters to every edge and runs 1.5–2× slower (144 req/s on the thread during training, 230 after). The edge frequencies are real, but the layout is tuned to a program that spends time updating counters that never run in production.
2. PGO makes GCC more aggressive as well as better informed. With `-fprofile-use` it does more inlining, loop peeling and function reordering. PHP's interpreter is a very large switch with a lot of cold code, and profile-driven inlining can bloat the hot path and cost instruction cache. `-falign-functions=32` adds padding on top.
3. The JIT is itself a big C program. It compiles PHP code while the request runs, so the profile also steers the optimiser inside the JIT compiler, and a fixed set of training applications may not represent the next trace it has to compile.
4. A GCC 15 code-generation issue specific to this combination. The result reproduced across three builds and both applications, but it's one compiler version on one CPU, so re-run the harness before generalising.

The conclusion from the previous post holds, more firmly now. With `opcache.jit=tracing`, the code that runs your PHP is generated at run time. Compiler flags reach the interpreter, the runtime helpers and the JIT compiler, but never the code that actually renders the page. Optimising that remaining 20 % harder can't buy 20 %, and here it bought negative numbers.

## Build problems along the way

Three things broke before anything ran, in case you try this yourself:

* `-fno-plt` with LTO doesn't link. bfd failed with hundreds of `undefined reference to '.L1'`-style errors: PLT-less calls plus LTO partitioning produced local labels with no definition. Dropping `-fno-plt` and `-flto-partition=max` fixed it.
* The PGO rebuild trips over `conftest.c`. The second `configure` reuses the same `/root/work/php-src-max/conftest.c` path, whose first-stage profile no longer matches, and GCC treats that as an error (`-Werror=coverage-mismatch`). Deleting the `*conftest*` profile files and adding `-Wno-error=coverage-mismatch` fixes it.
* My first training run silently did nothing. It finished in 47 seconds instead of 90, because the `.url` files written by the exercise script already contain a full URL and I was prefixing the host again, so `wrk` rejected every URL and the script swallowed the error. 779 `.gcda` files existed anyway, since starting and stopping FPM writes them. If a PGO result looks impossible, check that the training actually made requests.

## What I'd do

Keep the distribution package. Sury is as fast as any build I measured, nine patch releases newer than the Ubuntu archive, and its extensions are patched for the current PHP (PECL redis didn't compile on 8.5 at all until 6.3.0).

If you compile anyway, LTO is optional, and leave PGO off until you've measured it on your own workload. On this stack it was a 5–10 % loss.

Measure with the JIT in the state you ship. A PGO win on a JIT-off interpreter doesn't matter if production runs the tracing JIT.

The harness is in `tests/bench-php-matrix/` in [ubuntu-setup-script](https://github.com/droplinxuser/ubuntu-setup-script): `build-php-max.sh` (plain, LTO and PGO stages, every module from source), `train-php-pgo.sh`, `switch-php-arm.sh` and `bench-php-sources.sh`. The host went back to its pristine 696-package manifest afterwards.
