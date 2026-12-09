---
title: "Where nginx spends a cached forum page, profiled again"
date: 2026-12-09T11:35:00+08:00
description: "A perf profile of nginx workers serving cached XenForo pages: the maps, regexes and variables of the configuration are about 3 % of the samples; TLS and the kernel's TCP path are the rest."
tags: ["nginx", "perf", "xenforo", "benchmark"]
---

The nginx configuration behind my XenForo forums decides for each request whether a guest may get a cached page. That takes about twenty `map` blocks, a few regexes and some `if` conditions. I profiled the workers again to see whether any of it has become a slow route.

## The profile

wrk sent cached home-page requests over loopback HTTPS (4 threads, 100 connections) to a Xeon E-2236 pinned at 3.6 GHz, while `perf record -g` sampled the nginx workers for 15 seconds.

| Where | Share of samples |
|---|---:|
| kernel (TCP, loopback, netfilter, page handling) | 49 % |
| nginx binary (mostly AWS-LC's TLS code) | 42 % |
| libc (memory copies) | 8 % |

nginx's own HTTP code is small inside that 42 %: complex values 0.8 %, variable lookups 0.5 %, file-cache lookups 0.5 %, header parsing 0.5 %, map hash lookups 0.4 %. Together they come to about 3 %.

## One kernel item

`kernel_init_pages` took 3.5 %. That is Ubuntu's `init_on_alloc=1` hardening, which zeroes every page the kernel hands out. Turning it off would save part of that, at the cost of a protection against information leaks between processes. It is a security trade-off, so I am only reporting it.

## Result

No map, `if` or regex stands out, the same result as the previous cycle's test that removed each construct in turn. A cached page's cost is TLS and TCP.
