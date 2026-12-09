---
title: "One idempotent script for the whole Ubuntu web stack"
date: 2026-11-18T10:15:00+08:00
lastmod: 2026-12-10T01:20:00+08:00
sticky: true
description: "nginx, PHP and Valkey compiled from source, plus MariaDB, Elasticsearch and Centrifugo, from a single Bash entry point that is safe to run again: what setup.sh 1.22.57 installs, its commands, and how to use it."
tags: ["ubuntu", "automation", "bash"]
---

The setup script behind most of these notes builds a complete web server for PHP sites (XenForo, WordPress, Chevereto and others) from one Bash command. Its one rule: **every run must be safe to repeat**. Run it once to install, run it again to update and re-tune, and the result is the same as a fresh install on the same hardware.

This page covers **setup.sh 1.22.57**: what it installs, how to use it and what it will not touch. The source is [droplinxuser/ubuntu-setup-script](https://github.com/droplinxuser/ubuntu-setup-script); its README has every detail.

## What you get

| Component | How it is installed |
|---|---|
| nginx | compiled from nginx.org mainline, with its configuration tree from [server-configs-nginx](https://github.com/droplinxuser/server-configs-nginx) |
| PHP-FPM and CLI | compiled from php.net (8.1 or newer) |
| Valkey (Redis-compatible cache) | compiled from its GitHub release |
| MariaDB, Elasticsearch | Ubuntu and Elastic packages |
| Centrifugo (realtime for XenForo) | the upstream release binary |
| Anubis (optional bot challenge) | compiled from a trimmed fork |

Every compiled binary is built on the host with clang at `-O3 -march=native`, Ubuntu's hardening flags, link-time optimisation and LLVM BOLT, and contains only what the host's sites use. Each download is checked against its project's signature or published hash. Why compile at all: [dropping the packages](/posts/nginx-from-source-and-no-packages/).

## Requirements

- **Ubuntu 26.04 LTS or newer** for installs (`--optimize` and the maintenance commands also run on 22.04 and 24.04).
- x86-64 or arm64, Bash 4.4+, root.
- **4 GB of RAM** (`MemTotal` ≥ 3500 MB) for anything beyond nginx. Smaller hosts get nginx only, because a compiler beside MariaDB on 1–2 GB can run out of memory and take the site down.
- 6 GB free on `/var/cache` and 2 GB on `/` for builds.
- One PHP version per host; `--upgrade-php` switches it.

The script changes hostname, resolver, sysctls, limits, firewall and timezone. Try it on a disposable server first.

## Quick start

A minimal web server:

```bash
sudo bash setup.sh --basic --nginx --php
```

A full stack:

```bash
sudo bash setup.sh \
  --basic host=web1.example.com time=Asia/Manila \
  --nginx --php ver=8.5 \
  --mariadb user=demo pass=temp \
  --valkey --elastic --others all
```

Then add a site:

```bash
sudo bash setup.sh --domain example.com app=xf db=forum user=forum pass=secret
```

Add `--dry-run` to any command to see the plan without changing anything.

## Commands

| Command | Purpose |
|---|---|
| `--basic [host=] [time=] [auto_updates=]` | OS baseline; required for every install |
| `--nginx [anubis=on\|off]` | nginx and its config tree, optional Anubis gate |
| `--php [ver=] [ext=]` | PHP-FPM and CLI |
| `--mariadb user= pass= [size=] [bind=]` | MariaDB |
| `--valkey [ram=] [policy=]` | Valkey |
| `--elastic [host=] [ram=]` | Elasticsearch |
| `--centrifugo [opts]` | realtime server for the USS Accelerator XenForo add-on |
| `--others ITEM... \| all` | helpers: `smartmon`, `nvme`, `gif`, `nodejs`, `sysstat` |
| `--domain DOMAIN [app=] [db=] [user=] [pass=] [sql=]` | vhost, certificate, optional database and import |
| `--optimize [ext=] [auto_updates=] [anubis=]` | update packages, rebuild stale builds, re-tune everything installed |
| `--upgrade-php=X.Y` | switch PHP to another series |
| `--diagnostics` | read-only report with credentials redacted |
| `--restart-all` | ordered restart of every active service |
| `--purge [TARGET...]` | remove the builds and services, restore recorded settings |
| `--dry-run` / `--check` | print the plan as a normal user |

Only the services named on the command line are touched.

## Why repeating a run is safe

Most provisioning scripts work once. The second run appends a directive twice, resets a user, or restarts a service halfway through writing its config. The quieter failure is drift: the server patched twice no longer matches the one installed yesterday, and nothing describes the difference.

The script avoids both:

- **Every file is generated, never appended to.** A repeat run with nothing to change reloads and restarts nothing.
- **Originals are recorded** under `/var/lib/setup.sh`, so `--purge` restores what was there instead of assuming a default.
- **Install and `--optimize` agree byte for byte.** The tests check that a fresh install followed by `--optimize` changes nothing.
- **A new build never replaces a working one until it passes its checks.** The running binary keeps serving meanwhile.

## What `--basic` sets up

- Hostname (default `<threads>c-<RAM>g-<storage>`, e.g. `8c-32g-1T`) and timezone (default `Asia/Manila`); a repeat run keeps the current ones.
- The OS profile: sysctls, limits, the `performance` governor on dedicated hosts, swap when there is too little (half of RAM, 1–8 GB).
- A resolver drop-in, apt mirror failover and a full package upgrade.
- UFW: deny incoming, `ufw limit` on SSH, 80 and 443 open.
- Cron jobs: nightly `www-data` ownership repair of `/var/www`, the Cloudflare IP list, nightly MariaDB backups, WordPress and XenForo job runners.
- **CPU mitigations off** (`mitigations=off` in GRUB, at the next reboot). This is faster, and it removes the kernel's protection between local processes: it is meant for single-tenant servers reached with SSH keys only. `--purge basic` restores the default.
- **Automatic updates off** by default. The intended routine is a regular `--optimize`; `auto_updates=on` turns unattended upgrades and daily rebuilds on for hosts without one.

## The services

**nginx.** Only the modules the config tree uses are built (no HTTP/3, mail or stream). The server never names itself in headers or error pages, and one small neutral error page is compiled in. Responses are compressed with Brotli and gzip. XenForo, WordPress and Chevereto get a guest page cache, reported in an `X-Cache-Status` header. Logins, registration, password resets, search and contact forms are rate-limited to 20 a minute per address after a burst of 10, behind Cloudflare too.

**Anubis (optional).** `anubis=on` adds a proof-of-work challenge in front of PHP pages nginx cannot serve from cache. Cached pages, static files, loopback and verified search crawlers are never challenged; other visitors get four uncached pages a minute before the fifth is challenged, and a solved challenge lasts 7 days. Details: [Anubis for uncached PHP pages](/posts/anubis-back-for-uncached-php-pages-only/).

**PHP-FPM.** The build carries exactly the extensions the host's applications need, detected from the sites on disk, plus any added with `ext=` (`-NAME` drops one). php-fpm is optimised with a profile recorded from the host's own pages (PGO) and BOLT. The pool is `pm = static`: one worker per CPU with a local database on flash, 1.5 on shared CPUs or with a remote database, 2 on spinning disks, capped by memory ([how many workers](/posts/how-many-php-fpm-workers-for-xenforo/)). OPcache, the tracing JIT and the realpath cache are sized from RAM.

**MariaDB.** `size=auto` sets the buffer pool to the live data plus 5 %, so it grows as the database grows; run `--optimize` after a large import. The rest of the profile (redo log, I/O capacity, thread pool, connections, query cache) comes from the hardware. MyISAM and Aria tables move to InnoDB online, one at a time. It listens on `127.0.0.1` by default and port 3306 is never opened. Nightly dumps keep 7 days per database.

**Valkey.** Unix socket only (`/run/valkey/valkey.sock`); `--optimize` moves WordPress, XenForo, Chevereto and PHP sessions to the socket. Memory is the data size plus 20 %, and RDB snapshots keep the cache across restarts.

**Elasticsearch.** Single node on `localhost`, heap sized from the index, with the yellow health of a single node fixed.

**Centrifugo.** Live posts, typing and presence for the USS Accelerator XenForo add-on. It listens on loopback only, nginx proxies one WebSocket location, and secrets are generated on the host and never taken from the command line. A repeat run with the same options restarts nothing ([what open WebSockets cost](/posts/what-open-websockets-cost-a-xenforo-server/)).

## Sites: `--domain`

`--domain` creates the document root (`/var/www/<domain>/public`), a self-signed certificate for Cloudflare *Full* mode and a tested vhost. Templates: `basic`, `xf`, `wordpress`, `flarum`, `pingvin`, `chevereto`, `polr`, `lychee`, `shlink`, `sfs`, `php`, `node`. With `db=` it creates the database, and `sql=` imports a dump into an empty one. It never installs application code or overwrites an existing vhost or database, and it ends with the same tuning pass as `--optimize`.

## Keeping a host current: `--optimize`

Run it regularly; it is the update routine. In order, it:

1. upgrades Ubuntu's packages (restarting nothing itself);
2. rebuilds any source build whose release, CPU or extension set changed, while the old one serves;
3. applies the OS profile and the security pass;
4. syncs and tests the nginx tree, reloading only if it changed;
5. re-tunes PHP-FPM, MariaDB, Valkey and Elasticsearch from one shared memory plan;
6. writes a report to `/var/log/setup-optimize-<timestamp>.md`.

It never installs, starts or removes a service. A step that fails is rolled back and marked FAILED, and the run continues. The profile always comes from the hardware, so two identical servers end up identical.

**Changing PHP versions.** `--upgrade-php=8.4` (or any series from 8.1) checks that every site keeps its required extensions, builds the new version while the old one serves, and switches over in about a second. If a site fails afterwards, PHP and nginx roll back, and the previous build stays for a manual switch back.

## Security and the watchdog

Each `--basic` and `--optimize` also:

- hardens WordPress (`wp-config.php` 640, file editing off, a database user limited to the site's database);
- quarantines known webshells and reports risky files, admins and plugins;
- reports SSH password logins, public ports and a non-loopback Elasticsearch.

A **watchdog** restarts nginx, PHP-FPM, Valkey, MariaDB, Elasticsearch, and Centrifugo or Anubis when installed, when a service fails or hangs, at most 3 times an hour per service. `SETUP_SERVICE_WATCHDOG=0` removes it.

SSH hardening and origin firewalling are left to you on purpose: they depend on how the host is reached, and a wrong guess locks people out.

## Settings that stick

Feature choices are recorded in `/etc/default/setup-tuning` and kept by later runs, for example:

| Setting | Effect |
|---|---|
| `SETUP_AUTO_UPDATES=1` | automatic updates on |
| `SETUP_ANUBIS=1` | Anubis gate on |
| `SETUP_MARIADB_QUERY_CACHE=0` | query cache off |
| `SETUP_XF_JOB_CRON=0` | no managed XenForo job runner |
| `SETUP_SERVICE_WATCHDOG=0` | no watchdog |

Sizes and tuning values are not settings: they are recomputed from the hardware on every run, and hand edits to generated files are corrected by the next `--optimize`. Your own files beside the managed ones (extra PHP `.ini` files and pools, nginx `custom.d`, extra sysctl or MariaDB drop-ins) are kept.

## Maintenance

- `--diagnostics` writes one read-only report: hardware, services, builds, limits, certificates, logs, firewall, cron.
- `--restart-all` restarts every active service in dependency order with readiness checks.
- `--purge [all|basic|nginx|php|mariadb|valkey|centrifugo|elastic|others]` stops the services and removes the builds. It never deletes a database, certificate, configuration or log; `basic` restores the recorded OS settings.
- Keep `/var/cache/setup-*-build`: if the server moves to a different CPU, the builds are recompiled offline from those sources.

## Files

| Path | Purpose |
|---|---|
| `/var/lib/setup.sh/` | recorded originals for `--purge` |
| `/etc/default/setup-tuning` | feature choices kept across runs |
| `/usr/local/lib/setup-nginx/`, `setup-php/X.Y/`, `setup-valkey/` | the builds, their `build.info` and logs |
| `/var/cache/setup-*-build` | cached sources; keep them |
| `/etc/nginx/`, `/etc/php/X.Y/`, `/etc/mysql/mariadb.conf.d/`, `/etc/valkey/` | service configuration |
| `/var/www/logs/<service>/` | logs |
| `/var/log/setup-optimize-*.md` | run reports |

Credentials never go into the repository: the MariaDB password is written only to `/etc/mysqlbkup.cnf` on the host, and Centrifugo's secrets only to files on the host (`/etc/centrifugo/`, `/root/centrifugo-credentials.txt` and the add-on block in each board's `src/config.php`).

## Using it on an existing server

1. Run `--diagnostics` and read the report.
2. Run `--optimize --dry-run` and check the plan.
3. Make sure `/var/cache` has 6 GB free: the first `--optimize` compiles.
4. Run `--optimize` in a maintenance window, then `--diagnostics` again.

A server set up by a 1.21 release must first run `--optimize` from the `v1.22.35` tag; the current release refuses it until then.

## What it does not do

- It is not a configuration-management system: no agent, no inventory. The truth is the repository plus the state on the host.
- It does not change application schemas or data, only table engines.
- It does not patch a host on its own by default; a regular `--optimize` does.
- It does not replace monitoring: the watchdog restarts a dead service but does not tell you why.

Within those limits, any run on any supported host leaves a state you can describe, repeat and undo.
