---
title: "A dashboard for my Anubis gate, in one HTML file"
date: 2026-12-12T00:50:00+08:00
description: "My setup script now serves a small monitoring page for the Anubis bot gate: challenges, solve rate and time, gate decisions, CPU and memory. One static file behind basic auth, with a CSP that only allows its own code. Cloudflare's Rocket Loader broke it on the first try."
tags: ["anubis", "nginx", "cloudflare", "security", "benchmark"]
---

My setup script can put [Anubis](https://github.com/TecharoHQ/anubis) in front of the uncached PHP pages of a site. An address that asks for too many of them in a minute gets a proof-of-work challenge. [The gate is described here](/posts/anubis-back-for-uncached-php-pages-only/). Until this week, the only way to see what it was doing was to read its log.

Release 1.22.67 turned on Anubis's Prometheus counters and put them at `/setup-anubis-metrics` behind a login. That worked, but it was a wall of raw text that only a Prometheus server enjoys reading. I don't run Prometheus for two sites, so 1.22.68 replaced the text with a page.

## The page

![The dashboard in light mode: four cards with challenges issued (1,306), challenges solved (449), solve rate (34 %) and memory (40.8 MB of a 512 MB limit), then area charts of challenges and gate decisions per minute, CPU usage and memory usage](/img/posts/anubis-dashboard-light.jpg)

![The lower half in dark mode: CPU and memory charts, a histogram of how long browsers took to solve the challenge (median 1.3 s, 90 % within 4.9 s), a goroutine chart, and a table of decisions by rule](/img/posts/anubis-dashboard-dark.jpg)

The screenshots are from a local copy fed with sample counters, so the host name is a placeholder. The layout borrows from the clean card-and-area-chart look of server monitors like [Beszel](https://github.com/henrygd/beszel). The code is my own, in one HTML file of about 32 KB.

What it shows:

* **Totals since Anubis started**: challenges issued and solved, each with its current rate per minute, the share of challenges that were solved, and Anubis's memory against its limit.
* **Charts**: challenges issued and solved, gate decisions, CPU, memory and goroutines over the time the page has been open. The history survives a reload of the tab.
* **Time to solve**: a histogram from Anubis's own timing buckets, with the median, the 90th percentile and the average.
* **Decisions by rule**: what the gate decided and how often.

It refreshes every 10 seconds (5 seconds to a minute, or paused), stops while the tab is in the background, and follows the browser's light or dark setting unless you pick one.

Prometheus counters only count up, so the page works out rates from the difference between two readings. When any counter goes down, Anubis has restarted, so the page starts its charts over rather than drawing a negative rate. A gap of more than five minutes also starts them over, so a tab reopened the next morning doesn't draw one averaged line across the night.

## How nginx serves it

There are two exact locations, both behind the same basic-auth login:

* `/setup-anubis-metrics` returns the HTML file from the nginx config tree.
* `/setup-anubis-metrics/data` passes the request to the Unix socket where Anubis serves its counters. The visitor's `Authorization` header and cookies are not forwarded.

Both are GET-only, not logged, limited to 60 requests a minute per address after a burst of 30, and sent with `Cache-Control: no-store`. They also send `X-Accel-Expires: 0`, because the XenForo cache on my front proxies ignores `Cache-Control` but honours that header. They're exact locations, so they never reach PHP and never get the Anubis challenge themselves.

The script creates the login on the first run: a random 24-character password in a root-only file, and its hash in an htpasswd file nginx can read. Later runs keep it.

## A CSP that only allows the page itself

The page loads nothing from anywhere else: no font, no chart library, no CDN. Every number goes into the page as text through DOM calls, never as HTML. The Content-Security-Policy says so:

```
default-src 'none'; style-src 'sha256-…'; script-src 'sha256-…';
connect-src 'self'; img-src 'self' data:; base-uri 'none';
form-action 'none'; frame-ancestors 'none'
```

The style and script are inline and pinned by their SHA-256 hashes, so any other script, inline or loaded, is refused. Hashes are easy to forget when the file changes, so the setup script's unit tests compute both from the HTML and fail if they no longer match the nginx config.

## Rocket Loader broke it

On the first rollout, one of the two sites returned the page, but the page would never have run. Cloudflare served 190 bytes more than the file on disk. That site's Cloudflare zone has Rocket Loader on, which had done two things:

* changed `<script>` to `<script type="…-text/javascript">`, so the browser skips it until Rocket Loader starts it;
* added Rocket Loader's own script from `/cdn-cgi/`, which the CSP blocks.

So the page would have stayed at "Loading" forever. Release 1.22.69 marks the script `data-cfasync="false"`, which is Rocket Loader's documented opt-out, and both URLs now send `Cache-Control: no-store, no-transform` so a CDN leaves the body alone. The script's content didn't change, so its hash didn't either. After the fix, the page Cloudflare serves is byte for byte the file on disk.

Comparing the body that reaches the visitor with the file on disk is now part of how I check any HTML I deploy behind Cloudflare. A 200 with the right `Content-Type` proved nothing here.

## Does the metrics listener cost anything?

The counters are served by a second listener inside Anubis. The dashboard itself is a static file only fetched by someone with the login, but the listener runs all the time, so I measured it before turning it on.

Xeon E-2236 test host, XenForo with the gate on, wrk with 100 connections for 10 seconds per tier, 11-12 interleaved rounds per arm. Medians, listener off against on:

| Tier | listener off | listener on |
|---|---:|---:|
| guest, cached page | 44,800 req/s, p99 2.53 ms | 45,372, 2.47 ms |
| guest, uncached page | 505.6 | 511.5 |
| holds a pass (one Anubis check per page) | 484.8, p99 238.7 ms | 486.2, 219.5 ms |
| member with a pass | 405.4, p99 277 ms | 403.9, 283 ms |
| member without a pass | 404.0 | 404.5 |

All within noise, with no errors. The member row's p99 sits inside its own round-to-round spread of 263-292 ms. The listener waits on its socket and does nothing until someone opens the page.

## Result

Both sites with the gate now have the page. It answers the question I actually had: is the gate challenging anyone, and do real browsers get through? On one of them, about a third of challenges are solved, and half of those who solve it take under 1.3 seconds. The other two thirds never came back with an answer.
