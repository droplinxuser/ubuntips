---
title: "PHP 8.1-8.4 built with clang lose the fast VM"
date: 2026-12-09T11:00:00+08:00
description: "PHP only uses its HYBRID interpreter when the compiler supports global register variables, and clang doesn't. On PHP 8.4 the clang build is 40 % slower in the plain interpreter and 2.4 % slower with the JIT; PHP 8.5 is unaffected."
tags: ["php", "clang", "gcc", "benchmark"]
---

My setup script compiles PHP from source with clang, because its PGO and BOLT steps use LLVM tools. I was checking how that build picks its interpreter and found that PHP versions before 8.5 lose their fastest VM when built with clang.

## Why the compiler decides the VM

PHP can run its opcodes in several ways. The fastest one on x86-64 is HYBRID, which keeps two interpreter pointers in fixed CPU registers. That needs global register variables, a GCC extension. PHP's configure script tests for it and clang fails the test: clang identifies itself as GCC 4.2 and can't pin a variable to a general register. PHP 8.1-8.4 then fall back to the CALL VM, which makes a function call per opcode handler.

PHP 8.5 adds a third option for clang 19 and later. In the TAILCALL VM the handlers jump to each other with guaranteed tail calls, and a calling convention keeps the pointers in registers anyway.

## Measuring it

I built PHP 8.4.28 and 8.5.13 twice each on a Xeon E-2236 (clock pinned at 3.6 GHz), once with gcc 15.2 and once with clang 23, all with `-O3 -march=native` and no LTO or PGO. Each build ran `Zend/bench.php` five times, alternating builds. Times are seconds, lower is better:

| Build | VM | no OPcache | OPcache + tracing JIT |
|---|---|---:|---:|
| 8.4 gcc | HYBRID | 0.338 | 0.082 |
| 8.4 clang | CALL | 0.473 (+40 %) | 0.084 (+2.4 %) |
| 8.5 gcc | HYBRID | 0.332 | 0.080 |
| 8.5 clang | TAILCALL | 0.326 (-1.8 %) | 0.081 |

On PHP 8.5 the clang TAILCALL VM is as fast as gcc's HYBRID, so the default build is fine there. On 8.1-8.4 the interpreter is 40 % slower. The JIT hides most of that on this compute benchmark, but a real forum page runs far more interpreted code than `bench.php` does. To measure it on real pages I need a gcc build that goes through the whole PGO and BOLT pipeline, and that's what I'm building next. Until then, if a site can run PHP 8.5, it should.
