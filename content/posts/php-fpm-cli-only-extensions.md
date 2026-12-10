---
title: "pcntl was in my php-fpm all along"
date: 2026-12-10T05:25:00+08:00
description: "PHP builds php and php-fpm from one static module list, so pcntl's CLI-only setting never kept it out of php-fpm. A separate list for php-fpm removes pcntl, posix and phar from web requests, and costs nothing measurable."
tags: ["php", "php-fpm", "security", "benchmark"]
---

My setup script compiles PHP from source with a short extension list. Three of them, `pcntl`, `posix` and `phar`, are there for command-line tools: wp-cli and Composer are phar archives, and XenForo's `cmd.php` checks which user it runs as. A web request needs none of them. A security review flagged that `phar` and `posix` were compiled into php-fpm as well. Inside a web request, that gives code `phar://` stream access and functions like `posix_kill`. The suggested fix was to make them CLI-only, the way `pcntl` already was.

## The first fix didn't work

`pcntl`'s build file names a SAPI class, `cli`, as the fourth argument of `PHP_NEW_EXTENSION`, and the other two don't. So the first fix added that argument to `phar` and `posix` before `buildconf`. It built, and the unit tests that checked the patched file passed.

Then I rebuilt PHP 8.4 on the test host and ran `php-fpm -m`. It listed `pcntl`, `Phar` and `posix`, all three.

Here's why. PHP's configure writes two module lists, `main/internal_functions.c` and `main/internal_functions_cli.c`, and the `cli` class only keeps an extension out of the first one. But the first list is only used by a SAPI built as a module, like the old Apache handler or `embed`. Every program SAPI, `php` and `php-fpm` alike, links `internal_functions_cli.c`, so `pcntl` had always been in php-fpm too. My build's own check didn't catch it, because it allowed CLI-only extensions in php-fpm.

## A module list of its own

The fix now runs after configure and before `make`:

1. Copy `main/internal_functions_cli.c` to `main/internal_functions_fpm.c`, without the three extensions' headers and entries.
2. Add a compile rule for the copy to the Makefile.
3. Point the php-fpm link at the copy instead of the CLI list.

The extensions' object files are still linked into php-fpm, but nothing registers them, so their functions, classes and the `phar://` wrapper don't exist there. If the Makefile ever looks different, the build stops. The build's final check now refuses a php-fpm that still lists them.

On the rebuilt PHP 8.4, a test script served by php-fpm reports `posix_getpid`, `pcntl_fork`, the `Phar` class and the `phar` stream wrapper all missing. The CLI still has all three, and XenForo's `cmd.php` runs as before. My XenForo test run had no unexpected responses and nothing in PHP's error log.

This only applies to the three applications whose web code I've checked, which only call `posix_*` behind `function_exists()`: WordPress, XenForo and Chevereto. A server that also runs Laravel, Flarum or another PHP app keeps the extensions in php-fpm.

## Does it change speed?

Removing `phar` also removes its hooks on `fopen`, `file_exists` and similar functions, so this touches every request. I built PHP 8.4 twice with the same tool, once keeping the modules and once without, both without PGO. Then I swapped only the php-fpm binary between arms: three rounds, rotated order, clock pinned at 3.6 GHz, loopback `wrk` with 100 connections. Median req/s:

| Tier | Modules kept | Split |
|---|---:|---:|
| guest home (cached) | 144,816 | 144,820 (0.0 %) |
| guest thread (cached) | 105,639 | 104,604 (-1.0 %) |
| guest home (uncached) | 372 | 368 (-1.1 %) |
| guest thread (uncached) | 279 | 281 (+0.7 %) |
| member home | 329 | 329 (0.0 %) |
| member thread | 217 | 217 (0.0 %) |

In every row the two arms' ranges overlap, so there's no measurable difference.

The lesson I'm taking from this is to check the binary, not the build file. The first fix's tests checked that the patch changed the text, while the actual question was whether `php-fpm -m` still listed the modules.

## The same on AMD

I repeated the A/B on an AMD EPYC 7401P with PHP 8.6. Both php-fpm binaries came from one configured source tree (clang 23, no PGO), and the split was the only difference. They served a private XenForo copy for six rotated rounds. Median req/s, uncached:

| Tier | Modules kept | Split |
|---|---:|---:|
| guest home | 359.6 | 360.8 (+0.3 %) |
| guest thread | 423.5 | 427.2 (+0.9 %) |
| member home | 314.0 | 314.8 (+0.3 %) |
| member thread | 327.2 | 327.7 (+0.2 %) |

If anything, the split is slightly faster there. Either way, the security change costs nothing on either CPU.
