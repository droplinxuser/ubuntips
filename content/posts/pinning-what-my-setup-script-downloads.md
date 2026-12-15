---
title: "Pinning what my setup script downloads, and an Anubis fix for several tabs"
date: 2026-12-15T14:00:00+08:00
description: "Release 1.22.70 of my Ubuntu setup script stops trusting two branch heads it ran as root, stops executing its own tuning file, and fixes the Anubis error new visitors got when they opened several tabs at once. Measured against the previous release: nothing got slower."
tags: ["security", "anubis", "nginx", "benchmark"]
---

My setup script installs and tunes a web stack (nginx, PHP, MariaDB, Valkey, Elasticsearch) on Ubuntu servers. This cycle started with a full read of the repository, looking for anything that trusts more than it should. Three findings mattered more than the rest.

## Two branch heads, run as root

The script does not carry its nginx configuration or its MariaDB backup tool. It downloads both from their own repositories at run time. Until this release it took whatever the branch head was at that moment, with no hash.

Both contain code that runs as root: a daily script in the nginx tree refreshes Cloudflare's address ranges, and the backup tool runs every night. So anyone who could push to either repository could run code on every server at its next `--optimize`. That includes me, by mistake.

Release 1.22.70 pins both. `setup.sh` names one commit of each repository and the SHA-256 of its files:

```bash
readonly CONFIG_REPO_PIN="6414541..."
readonly CONFIG_TREE_SHA256="b44c0a9..."
```

The hash covers the unpacked files rather than the archive, because GitHub does not promise the same archive bytes forever. Every regular file is hashed, sorted by path, and the list is hashed again. A download that does not match is refused before anything in `/etc/nginx` changes:

```text
[INFO] Server configs: 641454119b67 verified (content SHA-256 b44c0a923b27)
```

A small release tool computes the pins from the two checkouts, and refuses a commit that isn't pushed yet. Pointing the script at another branch for testing still works, but the script then says the content is unverified.

## A config file that was a script

The script keeps per-host choices in `/etc/default/setup-tuning`, and it read that file by sourcing it. Sourcing runs every line as root, so a stray line in a file that looks like settings would run at the next start.

Now the script reads only the keys it writes itself. Each value must be plain or quoted, with no `$`, backticks or backslashes inside quotes. Anything else is skipped, and the run says which keys it ignored.

## Anubis and several tabs

The script can put [Anubis](https://github.com/TecharoHQ/anubis) in front of uncached PHP pages. My fork hands out one live challenge per address, so a scraper that never keeps cookies can't fill the store with a new challenge per request.

That had a side effect for real people. A new visitor who opened five threads in five tabs got five copies of the same challenge. The first tab to finish spent it, and the other four got an error page saying `double_spend`, with status 500.

The fix is small. A challenge that is already spent, has expired or is unknown now sends the browser back to the page it asked for, with a 302 and `Cache-Control: no-store`. By then the first tab has set the pass cookie, so the reload simply passes. If there's no cookie, the reload shows a fresh challenge. The redirect grants nothing, because the page is checked again. The same path now covers a challenge that died with an Anubis restart.

While I was in there, two answers that blamed the server for the client's doing changed from 500 to 400: cookies disabled, and a malformed answer. The challenge itself stays at 429, which crawlers treat as "come back later" rather than as the page.

## One palette

nginx's own error pages, the challenge page and the Anubis dashboard now share one palette: a red accent, charcoal, off-white and slate, with a dark mode. The error pages are compiled into nginx, so this change rebuilds nginx once on each server. The dashboard also gained an "All metrics" section that lists every number Anubis reports, with a filter.

## Did anything get slower?

I measured on the Xeon E-2236 test host, with the CPU clock pinned at 3.6 GHz: a fresh install of the previous release, the XenForo test forum, then the new release on the same host. Each page got three 10-second rounds at 100 connections over loopback HTTPS. The numbers are medians, in requests per second.

| Page | 1.22.69 | 1.22.70 |
|---|---:|---:|
| Guest home, cached | 143,736 | 141,303 |
| Guest thread, cached | 107,865 | 108,082 |
| Guest home, uncached | 407 | 401 |
| Guest thread, uncached | 376 | 402 |
| Member home | 362 | 360 |
| Member thread | 292 | 309 |

The differences on the home pages are inside the round-to-round noise. The two thread pages came out faster, but nothing in this release touches PHP, and the two releases ran one after the other rather than taking turns. So I'm not claiming them as a speedup.

The Anubis gate on its own made no difference either: all 55 gate probes pass on both releases, and the three gate tiers are within 1 % of each other.

That's also why I left Anubis's own settings alone, even though "more throughput" was on my list. A visitor with a pass is answered from nginx's verdict cache, so Anubis isn't on the hot path. For people, the real latency win was turning that error page into a reload.
