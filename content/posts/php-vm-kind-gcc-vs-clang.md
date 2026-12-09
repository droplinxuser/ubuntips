---
title: "PHP 8.1-8.4 built with clang lose the fast VM"
date: 2026-12-09T11:00:00+08:00
description: "PHP picks its HYBRID interpreter only when the compiler supports global register variables, which clang does not. On PHP 8.4 the clang build is 40 % slower in the plain interpreter and 2.4 % slower with the JIT; PHP 8.5 is unaffected."
tags: ["php", "clang", "gcc", "benchmark"]
---

My setup script compiles PHP from source with clang, because its PGO and BOLT steps use LLVM tools. While checking how that build chooses its interpreter, I found that PHP versions before 8.5 lose their fastest VM on clang.

## Why the VM changes

PHP has several ways to run its opcodes. The fastest on x86-64, HYBRID, keeps two interpreter pointers in fixed CPU registers. That needs global register variables, a GCC extension. PHP's configure script tests for it, and clang fails the test (clang identifies itself as GCC 4.2 and cannot pin a variable to a general register). PHP 8.1-8.4 then fall back to the CALL VM: a function call per opcode handler.

PHP 8.5 adds a third option for clang 19 and later: TAILCALL, where handlers jump to each other with guaranteed tail calls and a calling convention that keeps the pointers in registers anyway.

## The benchmark

PHP 8.4.28 and 8.5.13 were each built twice on a Xeon E-2236 (clock pinned at 3.6 GHz): gcc 15.2 and clang 23, same `-O3 -march=native`, no LTO or PGO. I ran `Zend/bench.php` five times per build, alternating builds. Times are seconds, lower is better:

| Build | VM | no OPcache | OPcache + tracing JIT |
|---|---|---:|---:|
| 8.4 gcc | HYBRID | 0.338 | 0.082 |
| 8.4 clang | CALL | 0.473 (+40 %) | 0.084 (+2.4 %) |
| 8.5 gcc | HYBRID | 0.332 | 0.080 |
| 8.5 clang | TAILCALL | 0.326 (-1.8 %) | 0.081 |

## Result

On PHP 8.5, clang's TAILCALL VM is as fast as gcc's HYBRID, so the default build is fine. On 8.1-8.4 the interpreter is 40 % slower; the JIT hides most of it on this compute benchmark, but a real forum page runs far more interpreted code than `bench.php` does. Measuring that on real pages needs a gcc build through the whole PGO and BOLT pipeline, which is the next thing to build. Until then, a site that can run PHP 8.5 should.
