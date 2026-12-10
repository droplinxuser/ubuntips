---
title: "Origin certificates behind Cloudflare: ECDSA and session tickets"
date: 2026-12-10T18:00:00+08:00
description: "An ECDSA P-256 origin certificate gave 25 % more TLS handshakes per second than RSA-2048 on a Xeon and twice as many on an AMD EPYC. Session tickets added 15-28 % on top, because AWS-LC resumes TLS 1.3 only with tickets."
tags: ["nginx", "tls", "cloudflare", "benchmark"]
---

Every site my setup script runs sits behind Cloudflare, and Cloudflare connects to the origin with a self-signed certificate (the zones use Full mode, not Full strict). Nobody but Cloudflare ever sees that certificate, so the only thing that matters about it is how cheap the handshake is. Until 1.22.60 the script made RSA-2048 pairs.

## How I measured

Loopback `wrk` with `Connection: close`, so every request is a full TLS handshake: 4 threads, 48 connections, 10 s, a small static file, three rounds in rotated order. nginx with AWS-LC, TLS 1.3. Xeon E-2236 with the clock pinned at 3.6 GHz, and an AMD EPYC 7401P. Handshakes per second, median with the range across rounds, and p99 on the Xeon:

| Arm | Xeon E-2236 | AMD EPYC 7401P |
|---|---:|---:|
| RSA-2048, tickets off | 4,471 [4,458-4,476], 29.8 ms | 1,805 [1,805-1,808] |
| ECDSA P-256, tickets off | 5,601 [5,601-5,603], 3.7 ms | 3,791 [3,644-4,037] |
| RSA-2048, tickets on | 6,473 [6,446-6,478], 2.8 ms | 4,787 [4,465-5,094] |
| ECDSA P-256, tickets on | 6,470 [6,415-6,495], 2.8 ms | 4,848 [4,477-5,169] |

## ECDSA

Signing with a P-256 key is much cheaper than an RSA-2048 private-key operation. The Xeon does 25 % more handshakes, and its p99 drops from 30 ms to under 4 ms. The older AMD part has slower RSA, so it gains more: 2.1 times as many handshakes.

P-256 is also the smallest certificate every client accepts. Ed25519 certificates would be smaller still, but browsers and many TLS libraries don't take them. Since 1.22.60 every pair the script generates is ECDSA P-256 (there is no RSA option), and a self-signed RSA pair that an older release made for a site is replaced once on the next `--optimize`. Certificates from a CA and pairs with other names are left alone.

## Session tickets

The second half of the table surprised me. With tickets off, AWS-LC resumes TLS 1.2 sessions from nginx's shared session cache (5 of 5 in my test), but it never resumes a TLS 1.3 session: curl and `openssl s_client` got a full handshake every time. With tickets on, TLS 1.3 sessions resume, and the clients that reconnect skip the expensive part. That is another 15 % on the Xeon and 28 % on AMD on top of ECDSA. Once sessions resume, the key type barely matters.

nginx 1.23.2 and later keep the ticket keys in the shared memory zone and rotate them, so tickets no longer mean one static key that lives as long as the server. I didn't set a key file. 0-RTT (TLS 1.3 early data) stays off, because early data can be replayed.

After the release was deployed: 6,481 handshakes/s, p99 2.8 ms, and two of two TLS 1.3 reconnections resumed.

## Two things that don't work with AWS-LC

* `ssl_prefer_server_ciphers on` has no effect on TLS 1.3: an OpenSSL client still picks AES-256-GCM.
* `ssl_conf_command` fails with "not supported on this platform", so the TLS 1.3 suite order can't be changed from nginx.

Neither matters behind Cloudflare, but they are worth knowing before trying to tune cipher order on an AWS-LC build.
