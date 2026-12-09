---
title: "Gladios against my Anubis gate on a XenForo forum"
date: 2026-12-10T00:30:00+08:00
description: "Gladios checks browsers inside nginx with njs instead of running a separate service like Anubis. On my XenForo test forum the two tied on every page that reaches PHP, though Gladios serves its challenge page four times faster."
tags: ["anubis", "gladios", "nginx", "xenforo", "benchmark"]
---

My setup script has an optional gate in front of a forum's uncached PHP pages. An address that asks for more than four uncached pages in a minute gets an [Anubis](https://github.com/TecharoHQ/anubis) proof-of-work page. Once solved, it gets a pass cookie for a week. nginx asks Anubis about that cookie through `auth_request`, and keeps a "valid" answer in its own cache for five minutes.

[Gladios](https://gladios.dev) does the same job without the service. The challenge page is a static file. The puzzle and the pass are HMACs, and nginx's JavaScript module (njs) checks them inside the worker that already holds the request. Nothing is stored, and there is no second process to keep alive. The code is MIT ([source](https://github.com/endel/gladios)); the gladiator on its page is not, though you can swap in your own image.

It looked like it could replace Anubis in my gate, so I tried it on the test forum.

## Getting njs into my nginx

Gladios needs njs, and my nginx is compiled from source without it. Gladios's one-line installer would `apt-get install libnginx-mod-http-js`, which is built for Ubuntu's own nginx, so I didn't run it. I copied the files by hand and built njs 1.0.2 as a dynamic module with the same recipe as the running nginx. The nginx version has to match exactly, and that caught me: my build tool resolves "latest", nginx 1.31.11 had come out since the running 1.31.10 was built, and a module built for 1.31.11 won't load into 1.31.10. With the version pinned, it built in about a minute and loaded into the existing PGO+BOLT binary.

The first smoke run turned up two problems.

The forum's vhost refuses anything under `/.something`, and the first requests to `/.gladios/api/challenge` came back 403. Gladios's own locations do win over that rule, but only inside the right server block, and my include had landed in the `www.` redirect server.

The second one matters more. My guest cache treats any cookie it doesn't recognise as a reason not to cache. With a `gladios` cookie, a cached page dropped from about 37,000 requests a second to 442, because every request went to PHP. The Anubis cookie has been on that allowlist since the gate shipped. I added `gladios` next to it for the real runs, but if you put Gladios in front of a cached site, check the same thing.

## The four setups

- **off**: no gate.
- **anubis**: my shipped gate (Anubis 1.29.0-pre1 from my fork).
- **gladios in the gate**: my gate with Gladios as the checker. The counter, the cache hand-off and the exemptions are unchanged; only the cookie check and the challenge page come from Gladios.
- **gladios stock**: Gladios the way its README installs it, one `include` in the server block.

njs was loaded in all four so the nginx binary was identical. The host was the Xeon E-2236 pinned at 3.6 GHz, with wrk over loopback HTTPS, 100 connections for 10 seconds. I ran five rounds in rotated order and checked every response body before each run, so a challenge page never counted as a page.

## Forum pages

| Requests a second (median of 5) | off | anubis | gladios in the gate | gladios stock |
|---|---:|---:|---:|---:|
| guest, cached page | 38,443 | 37,574 | 38,025 | 37,454 |
| guest, uncached page | 442 | 441 | 445 | 445 |
| pass holder, uncached page | | 441 | 440 | 439 |
| pass holder, cached page | | 37,817 | 37,262 | 34,560 |

The rounds overlap on every row except the last. An uncached forum page costs PHP about 24.5 ms of CPU, so a check that takes a few microseconds can't show up in requests a second.

It does show up in nginx's own CPU time. A pass holder's uncached page took 394 µs of nginx CPU with Anubis and 446 µs with Gladios. Anubis hardly gets asked, because its "valid" answer sits in nginx's cache for five minutes, while Gladios computes an HMAC in JavaScript on every request.

Stock Gladios also checks the pass on cached pages, and that's the one row that moved: cached pages for pass holders ran 8.6 % slower, and p99 went from 3.1 to 4.5 ms. My gate never checks a cached page.

## Serving the challenge

Here Gladios is clearly ahead:

| | Anubis | Gladios |
|---|---:|---:|
| challenge page, requests a second | 39,241 | 165,539 |
| p99 | 8.95 ms | 1.10 ms |
| CPU per challenge page | 158 µs (100 of it Anubis) | 48 µs |
| new puzzle (Gladios's API call) | part of the page | 137,293 / s |
| answer checked (Gladios, wrk) | | 110,404 / s |

Anubis renders its page for every request. Gladios's page is a file nginx sends straight from disk. That only matters when a lot of traffic is being challenged, but that is what a flood looks like.

I couldn't point wrk at Anubis's answer endpoint, because a solved Anubis challenge only works once. So I timed both the slow way: 200 round trips in a row (get a challenge, solve it, send the answer), repeated three times. Sending the answer took 3.92 ms with Anubis and 3.71 ms with Gladios, mostly the new TLS connection. Each round trip cost Anubis about 0.6 ms of CPU; Gladios used none outside nginx.

## What the visitor waits for

Both ask for the same work, 16 bits or about 65,000 SHA-256 hashes on average. I ran each project's own solver in Chromium on my workstation, 25 solves at a time, twice:

| Solve time | median | range |
|---|---:|---:|
| Anubis (6 workers) | 205 / 243 ms | 6-1,126 ms |
| Gladios (8 workers) | 196 / 240 ms | 9-1,149 ms |

There's no real difference, and both need JavaScript. One detail from the code: Anubis drops to a pure-JavaScript SHA-256 on Firefox, while Gladios uses the browser's built-in crypto everywhere.

## How each one behaves

I ran my gate's probe against Anubis (29 checks, all passed) and the same scenarios against both Gladios arms, each from its own IPv6 /64:

| | anubis | gladios in the gate | gladios stock |
|---|---|---|---|
| static files and cached pages | never counted | never counted | challenged |
| uncached pages without a pass | 5th in a minute challenged | 5th in a minute challenged | 1st challenged |
| challenge status | 429 | 200 | 200 |
| pass bound to the visitor's /64 | yes | yes | yes |
| forged or replayed pass | challenged | challenged, logged for fail2ban | challenged, logged for fail2ban |
| search-engine crawler addresses | never challenged | never challenged | challenged |
| when the checker breaks | Anubis down: pages served, 2 a second per address | bad setting: everyone challenged | same |
| memory | Anubis 24.8 MiB | njs adds about 22 MiB across nginx's processes | same |

Two of those rows need a word. Gladios on its own has no crawler list, so Googlebot gets the challenge page with a 200 and a `noindex`. You can give it the same daily address list my gate uses through its bypass setting, but you have to know to do that. The other is failure: the two fail in opposite directions. My Anubis gate fails open, with a rate limit. Gladios fails closed. With a secret that was too short, even a valid pass got the challenge, and the puzzle API answered 500.

## Staying with Anubis for now

The Anubis gate stays as it is, since the two tie on every page that reaches PHP. Switching would mean trading the Anubis process for a dynamic njs module that has to be rebuilt with every nginx update, plus a check on every page a pass holder opens, from a project that's six weeks old. What Gladios really has going for it is the challenge page, four times faster at a third of the CPU, and that would matter in a flood that gets as far as the challenge.

If I ever add it, it'll be the "in the gate" version: Gladios as the checker behind the same counter, cache rules and crawler list. That setup got the benefit of Gladios without stock mode challenging every image and every crawler.
