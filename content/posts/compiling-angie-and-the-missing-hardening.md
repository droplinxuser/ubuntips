---
title: "Compiling Angie too, and the hardening my compiled PHP was missing"
date: 2026-11-25T06:00:00+08:00
description: "Angie compiled from source served cached pages 4-6 % faster, and zlib-ng cut its gzip cost by a fifth. I also found my from-source php-fpm had been built without the stack protector and RELRO that the Ubuntu package has."
tags: ["angie", "nginx", "php", "php-fpm", "clang", "bolt", "pgo", "autofdo", "glibc", "zlib-ng", "brotli", "hardening", "performance", "benchmark"]
---

[The last post](/posts/why-the-from-source-php-was-slower/) ended with one compiled php-fpm, built from upstream sources. This round I went after the rest of the stack: Angie compiled the same way, glibc and libsystemd from source, smaller binaries, zlib-ng and Brotli, and the kind of optimisations a distribution like CachyOS uses. Same Xeon E-2236 test host, a fresh install with WordPress, XenForo and Chevereto, rotated benchmark rounds with the CPU clock pinned.

## A security gap first

Ubuntu's gcc turns on a set of hardening flags by default: stack protector, stack-clash probes, `_FORTIFY_SOURCE`, CET landing pads and full RELRO. Upstream clang from apt.llvm.org turns on none of them. So my compiled php-fpm had been built without all five, while the package it replaces has every one. I hadn't noticed. The build now passes them explicitly, for PHP and for every library it compiles. They cost 0.5-2 % before BOLT, and they stay.

## Angie from source

The configuration I deploy uses a small part of Angie: HTTP/1, 2 and 3, TLS, realip, pre-compressed files, threads and Brotli. The package also carries mail, stream, ACME, WebDAV, mp4 streaming, SSI, gRPC and more. The source build includes only what the configuration uses, with OpenSSL, PCRE2 and zlib-ng compiled in, built with clang `-O3 -march=native` and link-time optimisation:

| Cached guest page (req/s) | package | compiled |
|---|---:|---:|
| XenForo home | 115,148 | 122,195 (+6.1 %) |
| Chevereto image | 111,791 | 117,839 (+5.4 %) |
| XenForo thread | 108,464 | 113,621 (+4.8 %) |
| Chevereto explore | 112,752 | 118,060 (+4.7 %) |
| WordPress home | 76,393 | 79,286 (+3.8 %) |
| WordPress post | 73,524 | 76,177 (+3.6 %) |

Those numbers are before BOLT. Built the way `setup.sh` builds it now, with BOLT trained on 60 seconds of live traffic, the gains got bigger: WordPress guest pages +12.4 % and +11.5 %, XenForo +6.6 % and +4.4 %, Chevereto +6.1 % and +2.2 %. The binary is 13.5 MB and links nothing from Ubuntu except libc and libm. Logged-in pages didn't change, since PHP sets their pace.

The binary has its own prefix. It loads its own Brotli module from the same `modules-enabled/` directory and reads `/etc/angie` unchanged. Every start runs `angie -t` with the compiled build, and if the configuration needs a module the build leaves out, Angie falls back to the package.

## Gzip and Brotli

On these sites Angie compresses the logged-in pages, so compression costs Angie CPU, not PHP CPU. Per XenForo member page:

| Angie CPU per page | package | zlib 1.4 | zlib-ng 2.3.3 |
|---|---:|---:|---:|
| gzip | 1.19 ms | 1.15 ms | **0.94 ms** |
| Brotli (1.2.1 in both builds) | 1.91 ms | 1.83 ms | 1.82 ms |

zlib-ng cut the gzip cost by about a fifth, so the Angie build uses it. PHP gzips WordPress and Chevereto pages itself so the guest cache can store them compressed, and zlib-ng in PHP gave +7.3 % on uncached Chevereto pages. Both builds use it now. A PHP Brotli extension wouldn't help: none of the three applications compresses with it, and Angie already does.

## PGO and AutoFDO, the CachyOS way

CachyOS ships packages built for x86-64-v3, v4 and Zen 4, plus profile-guided builds of selected packages. A binary distribution has to pick one level for everyone. My builds compile on the server they run on with `-march=native`, which covers the same ground and targets the exact CPU. What I hadn't tried was profile feedback before BOLT, so I tried both kinds:

| Logged-in pages vs the package | XenForo thread | XenForo home | WordPress | Chevereto uncached |
|---|---:|---:|---:|---:|
| LTO + BOLT | **+10.6 %** | **+6.8 %** | +6.5 % | +3.8 % |
| instrumented PGO + BOLT | +8.3 % | +6.6 % | **+7.2 %** | **+4.9 %** |
| AutoFDO + BOLT | +6.4 % | +3.7 % | +3.6 % | +0.6 % |

Instrumented PGO means building an instrumented binary, running the real applications on it, then rebuilding with the profile. The result was mixed: slower on XenForo threads, slightly faster elsewhere. BOLT already reorders the code from a profile of the same traffic, and most of what PGO adds overlaps with that. AutoFDO (sampled profiles, which is what CachyOS uses for its kernel) was slower everywhere. Neither is worth a second build and a training run, so the build stays LTO + BOLT.

## A static glibc, and why it isn't the default

glibc 2.44 builds from source and links statically. The first problem was PHP's huge code pages feature, which copies the program's code to 2 MB pages by remapping it in place. Its remap function called `mmap` and `memcpy`, and in a static binary those live inside the code being remapped, so php-fpm crashed at startup. I patched the function to make its own system calls and the binary started.

It still served nothing. Every worker died with an assertion inside glibc. When a worker switches to the `www-data` user, glibc reads `/etc/nsswitch.conf`, which on Ubuntu lists `systemd` for user lookups. glibc then loads Ubuntu's `libnss_systemd`, which pulls Ubuntu's own glibc 2.43 into a program built with 2.44, and glibc refuses the mix. Making that work would mean shipping a whole private glibc runtime next to the binary. I didn't think that was worth it, so glibc stays Ubuntu's, as it is for every other package on the server, and the experiment code is gone.

libsystemd was easier. PHP-FPM calls exactly one function from it, `sd_notify()`, to tell systemd it's ready. A 50-line static implementation of that protocol replaces the library, and the compiled php-fpm now links only libc and libm.

## Smaller binaries

The binary that runs is now stripped: 48.4 MB with BOLT, down from 60.4 MB. `xmlreader` is gone (WordPress only uses it when libxml2 is broken), and so are about twenty OpenSSL ciphers and protocols nobody here uses. The linker also drops unused code and folds identical functions. Of what's left, 10.4 MB is fileinfo's built-in file-type database, which Chevereto and XenForo need for uploads.

## CI for the nginx repository

The configuration repository had no CI since 4 November, when the old workflows went out with the legacy files. It now installs Angie and runs `angie -t` against the tree and all 14 site templates on every push.
