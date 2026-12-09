---
title: "Where nginx spends a cached forum page, profiled again"
date: 2026-12-09T11:35:00+08:00
description: "I profiled nginx workers serving cached XenForo pages again. The configuration's maps, regexes and variables are about 3 % of the samples, and TLS and the kernel's TCP path account for the rest."
tags: ["nginx", "perf", "xenforo", "benchmark"]
---

For each request, the nginx configuration behind my XenForo forums decides whether a guest may get a cached page. That takes about twenty `map` blocks, a few regexes and some `if` conditions. I profiled the workers again to check none of it had turned into a slow path.

wrk sent cached home-page requests over loopback HTTPS (4 threads, 100 connections) to a Xeon E-2236 pinned at 3.6 GHz, while `perf record -g` sampled the nginx workers for 15 seconds.

| Where | Share of samples |
|---|---:|
| kernel (TCP, loopback, netfilter, page handling) | 49 % |
| nginx binary (mostly AWS-LC's TLS code) | 42 % |
| libc (memory copies) | 8 % |

nginx's own HTTP code is a small part of that 42 %: complex values 0.8 %, variable lookups 0.5 %, file-cache lookups 0.5 %, header parsing 0.5 %, map hash lookups 0.4 %. Together they come to about 3 %.

One kernel item stood out. `kernel_init_pages` took 3.5 %, which is Ubuntu's `init_on_alloc=1` hardening zeroing every page the kernel hands out. Turning that off would save part of it, but you'd lose a protection against information leaking between processes. That's a security trade-off, so I'm only reporting it here, not changing it.

No map, `if` or regex stands out. That matches the previous cycle's test, which removed each construct in turn. What a cached page costs is TLS and TCP.
