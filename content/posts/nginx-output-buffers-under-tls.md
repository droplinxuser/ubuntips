---
title: "nginx output_buffers under TLS: no size wins everywhere"
date: 2026-12-08T19:35:00+08:00
description: "Over TLS nginx can't use sendfile, so output_buffers decides how a static file gets read. Of four sizes on the Xeon test host, 2 128k was 5 % faster on a 1 MB file but 8 % slower on a 256 KB compressed one, so 2 512k stays."
tags: ["nginx", "tls", "performance", "benchmark"]
---

Without TLS, nginx hands a static file to the kernel with `sendfile` and never copies it. With TLS it has to encrypt the bytes first, so unless kernel TLS is on, nginx reads the file into its `output_buffers` and encrypts from there. My setup script ships `output_buffers 2 512k`, which means a download of 512 KB or more can hold up to 1 MB of buffers per connection. An audit flagged that as memory that might buy nothing, so I measured it.

The host was the Xeon E-2236 (clock pinned at 3.6 GHz) running nginx 1.31 over HTTPS on loopback. wrk ran 4 threads and 100 connections for 10 s per tier, three rounds with the arm order rotated, and every response body was checked. I used three static files from the forum's web root:

- a 1 MB binary, served as it is
- a 256 KB JavaScript file, compressed on the fly
- a 64 KB CSS file, compressed on the fly

Requests per second (median), with each arm's change against the shipped `2 512k`:

| File | 2 512k | 2 32k | 2 128k | 4 256k |
|---|---:|---:|---:|---:|
| 1 MB | 3,993 | -5.0 % | +5.4 % | +4.7 % |
| 256 KB js | 5,925 | -0.8 % | -7.8 % | -12.9 % |
| 64 KB css | 17,936 | +4.4 % | +1.8 % | -2.2 % |

Each file prefers a different buffer size. Smaller buffers help the small compressed file a little, and 128 KB buffers help the 1 MB file. The compressed 256 KB file does badly with anything but the largest single buffer. No arm is faster on all three, and my rule is that a change must not make any tier slower.

The memory worry is smaller than it looks, too. The buffers only exist while a response is being read, and a busy forum mostly serves small cached pages and assets.

So `output_buffers 2 512k` stays. If your server mostly sends large downloads over TLS, try `2 128k` on your own files.
