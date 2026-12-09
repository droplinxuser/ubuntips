---
title: "BOLT, PGO or both for PHP on a Xeon"
date: 2026-12-02T18:15:00+08:00
description: "I built PHP 8.5.13 four ways on the Xeon test host: plain, with BOLT, with clang PGO, and with both. BOLT and PGO each gave about 7 % on uncached XenForo pages, but PGO on top of the BOLT build I already ship added too little to become a default."
tags: ["php", "php-fpm", "clang", "llvm", "bolt", "pgo", "lto", "xenforo", "performance", "benchmark", "compiler"]
---

Nine days ago, [turning everything on made PHP slower](/posts/everything-on-lto-pgo-made-php-slower/): GCC with LTO and profile-guided optimisation lost 5-10 % against the distribution package. Since then [my setup script](/posts/nginx-from-source-and-no-packages/) has moved to a clang build of PHP with ThinLTO, `-march=native` and mimalloc, and it runs BOLT on that binary once the site has served real traffic. That's the build [the three-builds post](/posts/three-php-fpm-builds-package-clang-lean/) found 5-10 % faster than the package.

I wanted to give PGO another go on that build. The three-builds post did have clang PGO arms, but as an alternative to ThinLTO rather than on top of it, and ThinLTO plus BOLT beat PGO plus BOLT there. PGO had never been tried on the build the script actually ships, and clang's PGO is a different implementation from GCC's. So I compiled the same PHP four ways and measured all four in one run.

BOLT and PGO each came out about +7 % over the plain build, and both together +7 to +10 %. Against the BOLT build the script already ships, though, PGO only adds -1.1 to +2.4 %. That isn't enough for a default, so PGO stays out on CPUs where BOLT runs.

## Four builds of the same PHP

All four are PHP 8.5.13 from the same sources, with the same configure line, extensions and flags as the build the script installs.

| Build | What it adds |
|---|---|
| plain | ThinLTO, `-march=native`, mimalloc: the script's build before BOLT runs |
| + BOLT | what the script ships: the binary rewritten from 60 s of `perf` branch samples (LBR) taken under load |
| + PGO | LLVM IR PGO: an instrumented build trained on the mixed XenForo load, then rebuilt with `-fprofile-use` |
| + PGO + BOLT | the PGO build, then BOLT from 60 s of the same load |

BOLT and PGO both work on code layout: which branches are hot, which functions sit next to each other, what gets moved out of the way. They get there differently. PGO counts every edge in an instrumented build and feeds the counts back into the compiler. BOLT samples the finished binary using the CPU's own branch records and rewrites the machine code. I expected them to overlap a lot, and they did.

## Test setup

The host is a Xeon E-2236 (6 cores, 12 threads) with the clock pinned at 3.6 GHz, so turbo fade can't favour whichever arm runs first. It serves XenForo 2.3.14 on synthetic, seeded data (20,000 users, 10,000 threads, 100,000 posts), with 12 PHP-FPM workers and the tracing JIT on. Each tier ran for 10 s at 100 connections. I did 5 rounds, rotating the order of the four builds each round, and switched builds with a unit drop-in plus a PHP-FPM restart. The tables show the median of the five rounds, with the slowest and fastest round in brackets.

## Results

Requests per second, with each build compared to plain:

| Tier | plain | + BOLT (shipped) | + PGO | + PGO + BOLT |
|---|---:|---:|---:|---:|
| guest home (uncached) | 380 [368-383] | 409 (+7.6 %) [407-412] | 407 (+7.1 %) [405-407] | 419 (+10.3 %) [403-421] |
| guest thread (uncached) | 286 [285-286] | 305 (+6.6 %) [305-308] | 306 (+7.0 %) [304-306] | 312 (+9.1 %) [310-313] |
| member home | 324 [310-331] | 352 (+8.6 %) [340-355] | 346 (+6.8 %) [335-351] | 348 (+7.4 %) [344-358] |
| member thread | 215 [209-217] | 232 (+7.9 %) [227-234] | 229 (+6.5 %) [221-230] | 236 (+9.8 %) [231-236] |

Median p99 latency moved the same way. On the member thread it went from 702 ms plain to 649 ms with BOLT, 644 ms with PGO and 635 ms with both.

I left the cached guest tiers out of the table. They never reach PHP; nginx serves them from its cache at around 145,000 and 106,000 requests per second. The four builds landed between -2.5 % and +0.9 % there with overlapping ranges, which is just nginx noise.

What matters for the script is the last column against the second:

| Tier | + BOLT (shipped) | + PGO + BOLT | Change |
|---|---:|---:|---:|
| guest home (uncached) | 409 | 419 | +2.4 % (ranges overlap) |
| guest thread (uncached) | 305 | 312 | +2.3 % |
| member home | 352 | 348 | -1.1 % |
| member thread | 232 | 236 | +1.7 % |

Two earlier, partial runs agree. The first compared PGO alone with the plain and BOLT builds: two clean rounds, +4.9 to +6.7 % for PGO and +6.5 to +7.6 % for BOLT. I threw out its other three rounds because they overlapped unrelated test runs on the same host. The second put PGO + BOLT against the shipped BOLT build for 5 rotated rounds and found +0.9 to +2.0 %.

## Why PGO doesn't go in

My rule for a default is at least +2 % on some tier, no tier slower, measured on both Intel and AMD. PGO + BOLT fails it twice: member home is 1.1 % slower, and the best tier's range overlaps the shipped build's. The earlier run topped out at exactly +2.0 %. BOLT has already taken most of what PGO offers, because they're fixing the same layout problem.

It would also cost something. Every PHP refresh would need an instrumented build, a training run under load with a single worker (see below), and a rebuild. That's a second full compile plus minutes of synthetic traffic on a production server, for a gain inside the rule's margin.

The exception is CPUs where BOLT can't run at all. There PGO is the only layout optimisation available. Older AMD CPUs have no LBR, so the script records `bolt=nolbr` and ships the plain build. That case has its own measurement and its own caveats: [PGO where BOLT cannot run](/posts/pgo-where-bolt-cannot-run-amd-zen-1/).

## Getting LLVM PGO to work with php-fpm

LLVM's PGO and php-fpm don't get along out of the box. I ran into four problems, in this order:

* **The profile runtime is a separate package.** `-fprofile-generate` links clang's profile runtime library. The LLVM packages from apt.llvm.org ship it in its own `libclang-rt-<version>-dev` package, and without it the instrumented build fails at link time.
* **Workers inherit the master's profile file.** The profile file name is decided when the process starts, and php-fpm's workers are forked from the master. They all write to the master's file when they exit, each one overwriting the others' counts. The name needs a pattern that differs per process, or a merge pattern.
* **`%m` merging corrupted the profile with 12 workers.** LLVM's `%m` pattern makes processes merge into a shared file in place. With twelve busy workers exiting at once, the merged profile came out corrupt. Training with `pm.max_children=1` gave a clean profile. One worker serves less traffic, but the profile records edge frequencies, not throughput, so that doesn't matter.
* **Profile names embed the build directory.** Static functions are named in the profile by their source file path, so the training build and the `-fprofile-use` rebuild have to compile in the same directory. Otherwise every static function's profile silently goes missing. A fixed work directory solved it.

## Why this differs from the GCC attempt

The [GCC attempt](/posts/everything-on-lto-pgo-made-php-slower/) and this one disagree: there PGO cost 5-10 %, here it gains about 7 % over the same build without it. A lot of things differ between the two, and I didn't isolate which one decided it:

| | GCC attempt (November) | This run |
|---|---|---|
| Compiler and PGO | GCC 15, gcov-style `-fprofile-generate` | clang, LLVM IR PGO |
| PHP VM | GCC build, global registers off by a harness bug | clang's tail-call VM |
| Baseline | the distribution package | the same build without PGO |
| Extra flags | `-falign-functions=32`, `-fno-semantic-interposition` | none beyond the shipped build |
| Training | XenForo and WordPress traffic | XenForo only, one worker |

The harness bug alone, found in [the three-builds post](/posts/three-php-fpm-builds-package-clang-lean/), handicapped every GCC arm in that round. The old post's main lesson still holds: train with the JIT in the state you ship, and measure the same way.

## Not covered

- **Only XenForo.** WordPress and Chevereto weren't in the training or the benchmark.
- **One Intel CPU.** The Xeon is one generation of one vendor. The AMD side is in [its own post](/posts/pgo-where-bolt-cannot-run-amd-zen-1/).
- **The CLI.** These numbers are PHP-FPM with the JIT on. I didn't measure the CLI (opcache off) on the Xeon.
- **PGO for nginx and Valkey.** Not tried. Their share of CPU time in a XenForo request is a few percent.

So the script stays as it is: BOLT where the CPU has branch records, the plain ThinLTO build where it doesn't. Whether PGO should go on the CPUs without LBR is still open.
