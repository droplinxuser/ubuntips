---
title: "Is a compiled PHP faster? Four builds on one Xeon"
date: 2026-11-23T16:00:00+08:00
description: "I compared Sury packages, Ubuntu's archive and PHP built from source with -O3 -march=native. On a PHP-bound forum the difference was inside the noise, because the tracing JIT generates the hot code."
tags: ["php", "php-fpm", "opcache", "jit", "xenforo", "wordpress", "performance", "benchmark", "compiler"]
---

Most PHP tuning guides get around to the same advice: compile PHP yourself with `-O3 -march=native` and build only the extensions you use. It sounds free. My stack is PHP-bound (92 % of a logged-in XenForo thread page is PHP-FPM CPU), so if the advice held it would be the biggest win left on the server.

It didn't hold here. With the tracing JIT on, the hot code is generated at run time and never goes through the C compiler at all.

## Four ways to install the same PHP

The test host is the one I use for these audits: a Xeon E-2236 (6 cores / 12 threads, 62 GB, NVMe RAID0), Ubuntu 26.04, Angie, MariaDB, Valkey, and the same three applications as every cycle (WordPress 7.1.4, XenForo 2.3.13 and Chevereto 4.5.9-pro), with 100 loopback connections through TLS.

| Arm | What it is | Version | Flags |
|---|---|---|---|
| Sury | what my [setup script](/posts/one-idempotent-script/) installs | 8.5.13 | `-O2`, generic, hardening, no LTO |
| Ubuntu | the 26.04 archive, no third-party key | 8.5.4 | `-O2`, generic, hardening |
| Source, generic | php.net tarball, minimal XenForo modules | 8.5.13 | `-O2 -march=x86-64` |
| Source, native | same, with CentminMod's Intel flags | 8.5.13 | `-O3 -m64 -march=native` |

The native build is the one people recommend. CentminMod's installer sets `MARCH_TARGETNATIVE=y` and leaves LTO and PGO off by default, which comes out as `-O3 -m64 -march=<cpu> -pipe`; on this Coffee Lake Xeon that's `skylake`. The binary really is different: 26,148 AVX2 instructions in `php-fpm`, against 171 in the distribution builds.

The source builds include only what XenForo needs: mysqli, gd, curl, mbstring, xml, zip, gmp, OPcache. PECL redis 6.2.0 doesn't compile on PHP 8.5 (`php_smart_string.h` was removed) and PECL imagick 3.8.0 predates it, so redis, igbinary and imagick come from the distribution packages on every arm. That actually helps the test, since the extension code is identical and only the PHP binary changes.

All four arms read the same managed `php.ini` and pool: 12 static workers, 512 MB OPcache, tracing JIT with a 64 MB buffer, huge code pages, and an OPcache script table sized for the real file count (130,987, a lot of them in Chevereto's vendor directory). I pinned the clock at 3.6 GHz because this host's turbo is power-limited and PHP CPU per request follows the clock 1:1, which I learned in the [last cycle](/posts/who-compresses-a-logged-in-xenforo-page/).

## No measurable difference

Three rounds, arms rotated forward and backward inside every round, medians in requests per second with the spread in parentheses:

| Tier | Sury | Ubuntu | Source generic | Source native |
|---|---:|---:|---:|---:|
| WordPress member home | 141 (128–142) | 142 (130–143) | 141 (140–142) | 141 (130–142) |
| WordPress member post | 133 (126–133) | 133 (122–133) | 132 (125–133) | 133 (123–134) |
| XenForo member home | 446 (443–449) | 430 (413–447) | 447 (417–451) | 453 (416–454) |
| XenForo member thread | 248 (248–250) | 250 (231–250) | 244 (231–251) | 252 (234–253) |
| Chevereto guest home (uncached) | 1448 (1439–1489) | 1461 (1368–1478) | 1320 (1317–1415) | 1447 (1292–1460) |

WordPress is flat. XenForo ranges from −3.8 % to +1.6 % with spreads that overlap the baseline. The only thing that looks like a difference is the generic build on Chevereto's uncached home, and that tier isn't PHP-bound at all (1.35 cores busy), so I read it as an outlier. Nothing clears the ~3 % bar I use for shipping a change.

A CLI probe made it clearer. I wrote a small script with three sections (C builtins such as json, preg, string functions, hash and sort; object work; and a userland loop) and ran each arm 15 times without FPM, so there's no scheduler noise:

| Section | Sury | Ubuntu | Source generic | Source native |
|---|---:|---:|---:|---:|
| C builtins, ms | 3.018 | 3.013 | 3.184 | 3.076 |
| Objects, ms | 0.519 | 0.530 | 0.519 | 0.527 |
| Loops (JIT), ms | 0.218 | 0.215 | 0.218 | 0.218 |

`-O3 -march=native` was 1.9 % slower than Sury's plain `-O2` on the C-builtin section, and the generic source build was 5.5 % slower. The loop section is identical to the microsecond on all four builds.

## Why the compiler can't help much

With `opcache.jit=tracing` on, the hot PHP code is turned into machine code by the JIT at run time. That code is the same no matter which C compiler built the interpreter, which is why the loop section doesn't move. The C flags only reach the interpreter's own helpers and the extensions, and since the [previous cycle](/posts/who-compresses-a-logged-in-xenforo-page/) moved HTML compression from PHP to Angie, those helpers are a small share of a real page.

So a better-compiled interpreter can't speed up a workload whose hot path is JIT-generated code plus MariaDB I/O. The first table shows it too: XenForo member thread, the most PHP-bound tier, is also where all four arms sit within 3 % of each other.

## Ubuntu's own packages

Ubuntu 26.04's archive has PHP 8.5.4 with every extension these applications need, and it's as fast as Sury within the noise. I still didn't add a `repo=` switch to the installer. Sury is 9 patch releases newer (8.5.13 against 8.5.4), which is real security and bug-fix content, and PHP security releases land there first. And a second packaging path is a second thing to test; when the gain is zero, the cost has to be zero too.

## PHP 8.6 again

I also re-ran the version round trip, since trying the newest version that works is part of every cycle. `--upgrade-php=8.6` took 1:23 and carried 14 extensions with none skipped; going back to 8.5 took 1:12.

| Application | 8.5 | 8.6 | Keep |
|---|---|---|---|
| WordPress 7.1.4 | clean | clean | 8.6 |
| XenForo 2.3.13 | works; 2 vendor files fail `php -l` | production pages work, debug mode 500s on every page | 8.5 |
| Chevereto 4.5.9-pro | clean | clean | 8.6 |

The two XenForo vendor files (`braintree/Digest.php`, `laminas-mail/Transport/Null.php`) fail the linter on 8.5 as well, where they only break the payment and mail code paths. On 8.6, XenForo's debug mode turns the deprecations into a 500 on every page, which is reason enough to keep the forum on 8.5.

## Audit checks

Fresh install in 3:24 with 0 warnings; 1,496 unit checks, 227 dry runs, 67/67 security probes, 86/86 guest-cache cookie cases, and the functional suite at 0 unexpected on both 8.5 and 8.6. Two `--optimize` runs found 0 of 3,285 recorded facts different. The host went back to its pristine 696-package manifest with 0 changed files under `/etc` and mitigations back on. One small catch: the audit's `/etc/hosts` line had been appended to a file without a trailing newline, so removing it with `sed` left one behind. Truncating that byte restored the baseline digest.

## Notes for next time

Measure the workload, not the compiler. `-march=native` produced 26,000 AVX2 instructions and zero extra requests per second.

The JIT changes what compiler flags can do. On a JIT-off stack the interpreter is most of the work and flags matter more; here they reach a shrinking share of the time.

Check before building extensions for a new PHP minor. PECL redis didn't compile on 8.5 at all, and the distribution's patched build is the one that works.

The scripts are in `tests/bench-php-matrix/` in [ubuntu-setup-script](https://github.com/droplinxuser/ubuntu-setup-script), so when PHP 8.7 or a new JIT arrives I can answer the question again in an afternoon.
