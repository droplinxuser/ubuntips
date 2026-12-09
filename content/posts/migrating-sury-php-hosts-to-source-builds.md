---
title: "Five bugs I found before moving servers off Sury PHP and Angie packages"
date: 2026-11-26T11:00:00+08:00
description: "Before running my setup script's migration on live servers, I rehearsed it on a test box and in VMs for every PHP series from 8.1 to 8.6 and for Ubuntu 24.04. It broke in five different ways; once fixed, the compiled stack made cached pages 13-19 % faster and PHP pages up to 14 % faster."
tags: ["php", "nginx", "valkey", "migration", "ubuntu", "jit", "opcache", "benchmark"]
---

My servers still run the old way: Angie from its apt repository, PHP from the Sury repository, Valkey from Ubuntu's package. The current version of [my setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx, PHP and Valkey from source instead, and its `--optimize` run migrates an old host once. It builds everything while the packages keep serving, switches each service over, checks it, and only then removes the packages.

I had tested that migration on one host, Ubuntu 26.04 with PHP 8.5. My live servers aren't all like that; some run Ubuntu 24.04, some PHP 8.3. So before touching any of them, I set up the old stack with the previous release of the script and migrated it, for every PHP series from 8.1 to 8.6:

- PHP 8.5 with a second PHP 8.3 still running, on the test box itself (a Xeon E-2236);
- Ubuntu 24.04 with PHP 8.3 and Ubuntu's Valkey 7.2, in a VM;
- single PHP 8.1, 8.2, 8.4 and 8.6 hosts, in 8 GB VMs;
- a 2-core, 4 GB proxy that runs Angie only.

After each migration I ran the same checks: a walk through WordPress, XenForo and Chevereto as guest, member and admin, 78 security probes, and 109 cache-safety checks. The migration worked on the host shape I'd already tested and broke on the others, in five different ways.

## 1. Cron ran PHP without its extensions

During the switch, the migration hands `/etc/php/8.5/cli` over to the new build. But `/usr/bin/php8.5` stays Sury's binary until the old packages are removed. In that gap, Sury's PHP starts with a configuration directory it no longer recognises, and it loaded 2 of the 7 extensions the apps need.

On a single-version host the gap lasts seconds. On the host with a second PHP version it never closes, because the Sury packages can't be removed while 8.3 still uses them. My script runs WordPress and XenForo jobs every minute through `/usr/bin/php`, and every one of them would have failed quietly.

Now, at the switch, the old binary is moved aside with `dpkg-divert` and the new CLI takes its path. If a package update lands during the gap, it writes to the moved-aside copy, never to the path cron uses.

## 2. Valkey didn't compile on Ubuntu 24.04

The 24.04 host built nginx and PHP fine and then stopped at Valkey:

```
fmacros.h:83:5: error: expected parameter declarator
   83 | int sprintf(char *str, const char *format, ...)
```

Valkey re-declares `sprintf` to mark it deprecated. With `_FORTIFY_SOURCE=3`, Ubuntu 24.04's glibc defines `sprintf` as a macro when clang compiles. Valkey's Lua module includes the header after `<stdio.h>`, so the declaration turns into garbage. The newer glibc on 26.04 doesn't use that macro, which is why I'd never seen it. The build now skips that one declaration when `sprintf` is a macro. Ubuntu's Valkey kept serving until the fix, so nothing broke, and afterwards the 7.2 package was replaced by 9.2.

## 3. 61 MB of JIT buffer crashed PHP

The 8 GB VMs found the strangest one. On PHP 8.1, pages loaded fine, but logins and form posts returned 502. The kernel log showed workers dying on a jump into JIT code:

```
php-fpm: segfault at 5ff00a30 ... error 15 in anon_hugepage
```

On PHP 8.6 the service didn't start at all: `mprotect() failed [22]`. My script sizes OPcache at RAM/16 and the JIT buffer at an eighth of that. With 7.9 GB that's 495 MB and 61 MB, two odd numbers, and with huge pages the JIT region ends up badly aligned. I tested it on the 8.1 build, 40 rounds of five pages each:

| OPcache / JIT | segfaults | 502s |
|---|---:|---:|
| 495 / 61 MB | 10 | 200 |
| 495 / 60 MB | 0 | 0 |
| 496 / 61 MB | 0 | 0 |
| 494 / 60 MB | 0 | 0 |

PHP 8.5 accepts either size. The old Sury packages for 8.1, 8.2, 8.4 and 8.6 fail the same way. Both sizes are now rounded down to a whole 2 MB. My live PHP servers have 32 GB or more and were already on 512/64, so they were never affected.

## 4. "Reload: OK", and PHP was down

While I was chasing that bug, the script itself took PHP down. It wrote the bad JIT size and tested the config once, and the test passed. `systemctl reload` returned success. Half a second later the re-executed master exited. The report said "Reload: OK".

Reloads now wait three seconds and check that the master is still alive. A failed reload rolls back and starts the service again. And if a PHP service has crashed (as opposed to one I stopped myself), it's started again once its new configuration passes `php-fpm -t`.

## 5. PHP 8.6 drops old names that extensions still use

PHP 8.6 removed a pile of old compatibility macros: `zval_dtor`, `INI_STR`, `XtOffsetOf` and others. The igbinary and redis extensions still use them. Sury patches its own packages for this, and my build now restores those names too. That was enough for igbinary.

phpredis 6.3.0 needs more, because its session code uses internals that changed in 8.6. So for now the script only knows redis builds up to 8.5. An 8.6 host that needs redis (Chevereto, or XenForo with a Redis cache) is refused before anything is built, with that reason, and keeps its Sury PHP. An 8.6 host that doesn't need them migrates.

## What the migration buys

With the fixes in, every host migrated cleanly and passed all checks with zero segfaults, and a reboot brought every service back. Then I measured the gain. I set up the old PHP 8.5 stack on the test box again and ran 12 load tiers, 5 rounds, with the clock pinned at 3.6 GHz. Then I migrated, let the builds optimise themselves under traffic, rebooted, and ran the same tiers again. Medians of requests per second:

| Page | Angie + Sury | compiled | change |
|---|---:|---:|---:|
| WordPress home, guest (cached) | 99,561 | 113,001 | +13.5 % |
| XenForo thread, guest (cached) | 128,373 | 153,066 | +19.2 % |
| Chevereto explore, guest (cached) | 135,272 | 154,370 | +14.1 % |
| WordPress home, member | 141 | 152 | +7.8 % |
| XenForo home, member | 448 | 492 | +9.8 % |
| Chevereto home, guest (uncached) | 1,668 | 1,894 | +13.5 % |

PHP needed 8-14 % less CPU per page on those tiers. Three member tiers moved by less than the round-to-round spread, so I count them as ties.

The live servers get the fixed version on their next `--optimize`. Without these rehearsals, the first host to hit these bugs would have been a live 24.04 server.
