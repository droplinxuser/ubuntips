---
title: "The nginx trim filter didn't pay, and five setup options became automatic"
date: 2026-12-01T19:50:00+08:00
description: "Tengine's HTML trim filter made XenForo member pages 7-10 % smaller and every PHP-rendered page 1.6-3 % slower, so it didn't ship. The same release made five options automatic, shows progress during --optimize builds and fixes a root chown race in a nightly cron job."
tags: ["nginx", "xenforo", "php", "benchmark", "security"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx, PHP and Valkey from source and tunes them to the hardware it runs on. My list for this cycle was short: try the trim filter from Tengine, make a few remaining options automatic, and stop `--optimize` from looking frozen while it compiles. The audit that went with it also turned up a real security bug.

## Does stripping whitespace from HTML pay?

Tengine, Alibaba's nginx fork, ships `ngx_http_trim_filter_module`. It collapses runs of spaces and newlines in HTML and drops comments, and leaves `<pre>`, `<textarea>` and (by default) inline scripts and styles alone. It sounds like free bandwidth. The module still compiles against current nginx mainline (1.31.10) as a static module, so I built it from Tengine 3.1.0, pinned by commit and checksum, into two otherwise identical nginx binaries. Same recipe, same compiler flags, neither post-link optimised, so the only difference between them was the module.

Two details ended up deciding it. First, the filter skips anything that's already compressed. On my XenForo setup nginx compresses member pages itself (XenForo's own level-9 gzip costs too much PHP time, see [the earlier measurement](/posts/setup-script-1-22-5-before-and-after/)), so those pages get trimmed. Guest pages come out of the FastCGI cache as XenForo's own gzip body, so the filter never sees them. Second, it runs on every response, cache hits included, because nginx stores the upstream body and not the filtered one.

Here's what it saved. A member's forum index went from 17,695 to 16,471 bytes with gzip (-6.9 %) and from 21,516 to 19,380 with Brotli (-9.9 %). A long thread page shrank 7-8 %, and uncompressed pages 12-15 %. Pages rendered the same; after normalising whitespace, the only differences were per-request tokens.

For the cost I used a Xeon E-2236 test box (6 cores, 12 threads) with a XenForo 2.3.14 forum seeded with 20,000 members, 10,000 threads and 100,000 posts. Three rounds, arms rotated, CPU clock pinned at 3.6 GHz:

| Page | without | with trim |
|---|---:|---:|
| guest home, cached | 142,368 req/s | -2.4 % |
| guest thread, cached | 107,626 | +0.8 % |
| guest home, rendered by PHP | 367 | -1.6 % |
| guest thread, rendered by PHP | 370 | -3.0 % |
| member home | 328 | -1.8 % |
| member thread | 283 | -1.8 % |

On every PHP-rendered page, the slowest trim round was below the fastest round without it. My rule for a new default is at least 2 % faster somewhere and slower nowhere, so that's a clear no. And the bytes it saves are bytes a CDN in front of the server would compress again at the edge anyway.

Trimming the cached guest pages as well would mean dropping XenForo's gzip, and then nginx has to compress every cache hit instead of sending a stored, already-compressed body. I ran that arm too, and it taught me more than the rest of the test. Cached throughput fell from about 142,000 to 16,000 requests per second without the filter, and to 9,000 with it. A cache hit is cheap because the page is stored pre-compressed, and anything that touches the body on every hit throws that away.

## Four defaults re-checked

With every binary [optimised with BOLT](/posts/one-valkey-restart-per-run/) from live traffic (worth about 8 % on the PHP pages against the same build without it), I also put the current defaults up against their obvious alternatives:

| Setting | Default | Alternative | Outcome |
|---|---|---|---|
| PHP-FPM workers | 12 (one per thread) | 18, 24 | 1-5 % slower |
| OPcache JIT | tracing, 64 MB | function mode; 128 MB | 11-14 % and 3 % slower |
| nginx workers | 8 (two thirds of the threads) | 12 | 5 % slower on cached pages |
| MariaDB | thread pool | one thread per connection | 2.5-4.5 % slower |

None of them changes. I still think it's worth recording a loss, so the next time someone suggests "just give PHP more workers", the number is written down here.

## Five options removed

`--basic` took `server=dedi|vps`, `swap=` and `mitigations=`, and `--php` took `children=` and `max_requests=`. Every one of them already had an automatic value, and `--optimize` already ignored them and recomputed from the hardware. So installing with one of them gave you a server that the next `--optimize` quietly changed.

They're gone now. The server type is detected on every run, swap is half the RAM between 1 and 8 GB, CPU mitigations stay off (my standing choice for single-tenant, key-only servers), and the PHP pool is one static worker per logical CPU on a local database with flash storage. A command that still passes one of them stops before anything changes and names the release that removed it. Taking out the explicit worker count also removed a whole branch of the memory planner.

## Progress output during --optimize

`--optimize` rebuilds nginx, PHP or Valkey when a new release, a new CPU or a new set of PHP extensions makes the binary stale, and a PHP build takes several minutes. Until now the terminal showed "Optimizing installed services" and then nothing, because every build step only went into the final report. Now each step prints as it starts, with what's currently serving and why it's being replaced:

```text
PHP 8.5: rebuilding (now: build 8.5.13 (clang 23, recipe 5), bolt=0, ...) because
  extensions ... -> ...,igbinary,...,redis,..., redis none -> 6.3.0, igbinary none -> 3.2.16
PHP 8.5: build: still running (30 s; log: /usr/local/lib/setup-php/logs/php-8.5-....log)
```

Every 30 seconds a line names the step, the elapsed time and the log to tail. The BOLT passes, which sample a minute of live traffic each, do the same. The example above is a real one: the first `--optimize` after XenForo was uploaded found that the SV RedisCache add-on needs the `redis` and `igbinary` extensions, and rebuilt PHP with them.

## A nightly chown root could be tricked into

Every night the script's cron job made everything under `/var/www` owned by the web user, with `find /var/www ... -exec chown -h www-data:www-data {} +`. `-h` stops chown from following a symlink in the last part of the path, but `find` hands chown full paths, and chown resolves every directory in them again. A compromised PHP application runs as that web user and owns those directories. It could swap a directory for a symlink to `/etc` between find's read and the chown, and root would hand it `/etc/shadow`. The job now uses `-execdir`, which runs chown from inside each file's own directory on `./name`, and it only touches files that aren't already owned by the web user. An attacker would need a compromised application first, but this bug turned that into root.

The same review tightened the XenForo guest cache. Only the front controller (`index.php`) feeds it now. Before, a guest's GET to any other PHP script, such as an add-on's callback or `job.php`, could be stored for five minutes, and its side effect skipped on every hit. An AJAX request (XenForo's JavaScript sets `X-Requested-With`) is never served from the cache, and a response that starts a XenForo session is never stored. Against the old configuration on the same server, every page type stayed within noise (+0.7 % and -0.9 % on the cached pages over five rounds).

## Smaller fixes

- Build downloads refuse a redirect to plain HTTP.
- MySQLTuner moved out of the shell code. It was a 190 KB base64 blob that bash parsed on every run, and the payload file went from 199 KB to 9 KB.
- A Valkey setting that Valkey 8 ignores is no longer written. The change applies online, so the cache isn't restarted just to drop a dead line.
- The README now says what `--optimize` actually does when one service's tuning fails: it marks that service FAILED, carries on with the others and exits non-zero. It used to claim the run aborts.

Afterwards the test box went back to its recorded clean state: the same 701 packages, apart from ten newer versions from Ubuntu's own security updates.
