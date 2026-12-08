---
title: "CF-Connecting-IP should come from nginx, not from the client"
date: 2026-12-08T19:50:00+08:00
description: "A request that reaches an origin directly can send its own CF-Connecting-IP, and plugins that trust it believe it. nginx now sets it, and the other client-address headers are blanked. Release A/B on a Xeon test host: no tier slower than -0.3 %."
tags: ["nginx", "security", "cloudflare", "php", "benchmark"]
---

Behind Cloudflare, the visitor's address arrives in the `CF-Connecting-IP` header. My nginx configuration already turns Cloudflare's value into `$remote_addr` with the real IP module, and passes PHP its own verdict in `X-Real-IP` and `X-Forwarded-For`. It did not touch `CF-Connecting-IP` itself, nor `True-Client-IP`, `Client-IP` or `X-Cluster-Client-IP`. A request that reaches the origin directly, or a proxy in front of it, could set any of them to anything. Login limiters and security plugins configured to use `CF-Connecting-IP` would believe it, and so would XenForo bans.

## The change

nginx now decides the header. A map passes the client's value only when the direct peer is a trusted forwarder: loopback, or a proxy declared in `custom.d/trusted_proxies.map`. For anyone else it becomes `$remote_addr`. For a request through Cloudflare that is already the visitor's address, because the real IP module has taken it from Cloudflare's header:

```nginx
map "$trusted_forwarder:$http_cf_connecting_ip" $php_cf_connecting_ip {
    default $remote_addr;
    "1:"    $remote_addr;
    "~^1:.+$" $http_cf_connecting_ip;
}
```

PHP gets `HTTP_CF_CONNECTING_IP` from that map. Every proxied backend gets the same value as `CF-Connecting-IP`, and the other three headers are sent empty, because nothing here reads them. A CI guard fails the build if a FastCGI snippet or any file that sets `X-Real-IP` misses one of the four.

A probe sends forged values from the host's public address and reads back what PHP saw. The forged `CF-Connecting-IP` was replaced by the real peer and the other three were empty. A request from loopback, which counts as a trusted forwarder, kept its value.

## Does it cost anything?

The test host was a Xeon E-2236 (clock pinned at 3.6 GHz) running a seeded XenForo forum. The release A/B ran the previous nginx tree against the new one, each with the Anubis gate off and on, for three rounds in rotated order, using wrk over loopback HTTPS with 100 connections. The table gives median requests per second, with the change against the old tree with the gate off:

| Tier | old off | new off | old on | new on |
|---|---:|---:|---:|---:|
| guest home (cached) | 140,050 | +0.7 % | +0.2 % | +0.3 % |
| guest thread (cached) | 106,280 | +0.8 % | -0.7 % | -1.0 % |
| guest home (uncached) | 398 | +0.3 % | -2.3 % | +0.0 % |
| guest thread (uncached) | 391 | +0.5 % | +0.5 % | +1.3 % |
| member home | 352 | -0.3 % | +0.9 % | +0.6 % |
| member thread | 300 | +0.3 % | +0.3 % | +1.0 % |

Compared with the old tree in the same gate state, no tier of the new tree is slower than -0.3 %. That is inside the run-to-run spread. One map lookup and four constant parameters per request don't show up.

## Result

Shipped in release 1.22.53 with nginx tree 1.7.12. If your origin is meant to be reached only through Cloudflare, an origin lock that refuses everyone else is still the stronger fix. This change makes the headers trustworthy either way.
