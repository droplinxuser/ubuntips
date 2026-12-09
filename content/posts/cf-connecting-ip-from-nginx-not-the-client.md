---
title: "Letting nginx set CF-Connecting-IP instead of the client"
date: 2026-12-08T19:50:00+08:00
description: "A request that reaches an origin directly can send its own CF-Connecting-IP, and plugins that trust it will believe it. nginx now sets that header and blanks the other client-address headers, at no measurable cost."
tags: ["nginx", "security", "cloudflare", "php", "benchmark"]
---

Behind Cloudflare, the visitor's address arrives in the `CF-Connecting-IP` header. My nginx config already uses the real IP module to turn Cloudflare's value into `$remote_addr`, and hands PHP its own answer in `X-Real-IP` and `X-Forwarded-For`. What it didn't do was touch `CF-Connecting-IP` itself, or `True-Client-IP`, `Client-IP` and `X-Cluster-Client-IP`. Anyone reaching the origin directly, or reaching a proxy in front of it, could set those to whatever they liked. Login limiters and security plugins set up to read `CF-Connecting-IP` would believe it, and so would XenForo bans.

## How nginx sets it now

A map decides the value. The client's header is passed through only when the direct peer is a trusted forwarder, meaning loopback or a proxy listed in `custom.d/trusted_proxies.map`. For everyone else it becomes `$remote_addr`. For a request that came through Cloudflare, that's already the visitor's address, since the real IP module took it from Cloudflare's header:

```nginx
map "$trusted_forwarder:$http_cf_connecting_ip" $php_cf_connecting_ip {
    default $remote_addr;
    "1:"    $remote_addr;
    "~^1:.+$" $http_cf_connecting_ip;
}
```

PHP gets `HTTP_CF_CONNECTING_IP` from that map, and every proxied backend gets the same value as `CF-Connecting-IP`. The other three headers go out empty, because nothing on these servers reads them. A CI guard fails the build if a FastCGI snippet, or any file that sets `X-Real-IP`, leaves out one of the four.

To check it, a probe sends forged values from the host's public address and reads back what PHP saw. The forged `CF-Connecting-IP` had been replaced with the real peer, and the other three were empty. A request from loopback, which counts as a trusted forwarder, kept its value.

## Cost

Test host: Xeon E-2236 (clock pinned at 3.6 GHz) with a seeded XenForo forum. The release A/B ran the previous nginx tree against the new one, each with the Anubis gate off and on, three rounds in rotated order, wrk over loopback HTTPS with 100 connections. The first column is median requests per second for the old tree with the gate off; the others are the change against it:

| Tier | old off | new off | old on | new on |
|---|---:|---:|---:|---:|
| guest home (cached) | 140,050 | +0.7 % | +0.2 % | +0.3 % |
| guest thread (cached) | 106,280 | +0.8 % | -0.7 % | -1.0 % |
| guest home (uncached) | 398 | +0.3 % | -2.3 % | +0.0 % |
| guest thread (uncached) | 391 | +0.5 % | +0.5 % | +1.3 % |
| member home | 352 | -0.3 % | +0.9 % | +0.6 % |
| member thread | 300 | +0.3 % | +0.3 % | +1.0 % |

Against the old tree in the same gate state, no tier of the new tree is slower than -0.3 %, which is inside the run-to-run spread. One map lookup and four constant parameters per request don't show up.

This shipped in release 1.22.53 with nginx tree 1.7.12. If your origin should only ever be reached through Cloudflare, an origin lock that refuses everyone else is still the stronger fix. With this change the headers can be trusted either way.
