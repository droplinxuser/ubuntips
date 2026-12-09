---
title: "One idempotent script for the whole Ubuntu web stack"
date: 2026-11-18T10:15:00+08:00
lastmod: 2026-12-10T01:10:00+08:00
sticky: true
description: "nginx, PHP and Valkey compiled from source, plus MariaDB, Elasticsearch and Centrifugo, from a single Bash entry point: every command, option and safety rule of setup.sh 1.22.57 in one place."
tags: ["ubuntu", "automation", "bash"]
---

The setup script behind most of these notes has one rule: every run must be safe to repeat. That constraint shapes the whole design, and it is the part most provisioning scripts get wrong.

This post is the long version of the script's README, kept current with the release: what it installs, what each flag does, what it refuses to touch, and how to verify a host afterwards. It describes **setup.sh 1.22.57** (December 2026). The source is at [droplinxuser/ubuntu-setup-script](https://github.com/droplinxuser/ubuntu-setup-script); release notes are in its `CHANGELOG.md`.

## What changed since the first version of this post

The first version, written for the 1.21 line, described a stack of packages: Angie from its own repository, PHP from Sury, Valkey from apt. None of that is true any more.

- **nginx, PHP and Valkey are compiled from source** on every host, with clang, link-time optimisation and LLVM BOLT. There is no package mode and no fallback binary. The path there is in [Dropping the packages](/posts/nginx-from-source-and-no-packages/).
- **Angie was replaced by nginx.** Compiled with the same flags and modules, nginx was 0.5–1.5 % faster on cached pages and tied on PHP pages, and the configuration tree targets nginx anyway. See [which web server for a PHP origin](/posts/which-web-server-for-a-php-origin/).
- **php-fpm is built with profile-guided optimisation** from a crawl of the host's own sites ([PGO on by default](/posts/php-pgo-on-by-default/)).
- **Centrifugo** (`--centrifugo`) is new: the realtime server for a XenForo add-on, loopback only ([Centrifugo at forum scale](/posts/centrifugo-at-forum-scale/)).
- **Anubis came back** as an opt-in gate for uncached PHP pages only ([Anubis is back](/posts/anubis-back-for-uncached-php-pages-only/)).
- **A 4 GB rule**: below about 4 GB of RAM a host runs nginx only.
- **`--optimize` upgrades Ubuntu packages first** and fails over between apt mirrors ([upgrade Ubuntu first](/posts/upgrade-ubuntu-first-and-survive-a-dead-mirror/)).
- Options that became automatic or were removed: `server=`, `swap=` and `mitigations=` on `--basic`, `children=`/`max_requests=` on `--php`, `io_threads=` on `--valkey`. CPU mitigations are now always off (see below).

A 1.21 host is not upgraded in place by the current release: it is refused until it has been migrated with the v1.22.35 tag ([Upgrading from 1.21](#upgrading-from-121)).

## Why idempotence is the hard part

A script that only has to work once can do almost anything: append to a file, create a user, restart a service, assume the default config is still there. The second run is where the trouble starts. Appending twice duplicates a directive. Creating a user that already exists may reset its groups. Restarting a service in the middle of a config write can leave it running on half a file.

The usual failure is quieter than an error message. It is *drift*: the server installed six months ago and patched twice no longer matches the one installed yesterday, and nothing in the repository describes the difference. The next person to touch it is guessing.

So the script separates *recording* from *changing*, makes every write derived rather than appended, and gives every operation a preview. Compiling from source adds a second version of the same problem: a binary has to be reproducible from recorded versions, and a rebuild must never take down the one that is serving.

## Requirements

| Item | Detail |
|---|---|
| OS | Ubuntu **26.04 LTS or newer** for installs; `--optimize`, `--upgrade-php`, `--diagnostics`, `--restart-all` and `--purge` also accept 22.04 and 24.04 |
| CPU | x86-64 (Intel or AMD) or arm64. BOLT needs hardware branch records (Intel LBR, AMD Zen 4+) on bare metal; without them the build keeps its LTO binary |
| RAM | the **4 GB class** (`MemTotal` ≥ 3500 MB) for anything but nginx |
| Disk | a build refuses to start with less than 6 GB free on `/var/cache` or 2 GB on `/` |
| Shell | Bash 4.4+, root |
| Network | the Ubuntu archive, apt.llvm.org, nginx.org, php.net, GitHub (releases, the nginx config tree, the backup utility, a source mirror), the libraries' own sites, plus Elastic and NodeSource when those are selected |

A host can only run **one PHP-FPM version** at a time: nginx and the pool both use `/run/php/php-fpm.sock`. Changing versions is what `--upgrade-php` is for; `--php ver=X` is a first installation and refuses to replace a version that is already there.

## The command surface

`--basic` is required for every install, and all of its values are optional. Only the services named on the command line are touched.

| Command | Purpose |
|---|---|
| `--basic [host=] [time=] [auto_updates=]` | OS baseline; required for every install |
| `--nginx [anubis=on\|off]` | nginx built from source, its config tree, optional Anubis gate |
| `--php [ver=] [ext=]` | PHP-FPM and CLI built from source |
| `--mariadb user= pass= [size=] [bind=]` | MariaDB (apt package) |
| `--valkey [ram=] [policy=]` | Valkey built from source |
| `--elastic [host=] [ram=]` | Elasticsearch (apt package) |
| `--centrifugo [opts]` | realtime server for the USS Accelerator XenForo add-on |
| `--others ITEM... \| all` | helper packages |
| `--domain DOMAIN [app=] [db=] [user=] [pass=] [sql=]` | vhost, certificate, optional database |
| `--optimize [ext=] [auto_updates=] [anubis=]` | upgrade packages, rebuild stale builds, tune the OS and every installed service in place |
| `--upgrade-php=X.Y` | switch PHP to another series in place |
| `--diagnostics` | write a redacted, read-only report |
| `--restart-all` | ordered restart of every active service |
| `--purge [TARGET...]` | stop and disable services, remove the source builds, restore recorded settings |
| `--dry-run` / `--check` | validate and print the plan as a normal user; works with every command |

A full install looks like this:

```bash
sudo bash setup.sh \
  --basic host=web1.example.com time=Asia/Manila \
  --nginx --php ver=8.5 \
  --mariadb user=demo pass=temp size=auto bind=127.0.0.1 \
  --valkey --elastic host=localhost ram=4g --others all
```

On the Xeon E-2236 test host that took 10 min 15 s, including compiling nginx, PHP 8.5 and Valkey with LLVM. A minimal host:

```bash
sudo bash setup.sh --basic --nginx --php
```

## `--basic`

| Option | Default | Effect |
|---|---|---|
| `host=FQDN` | `<threads>c-<RAM>g-<storage>`, e.g. `8c-32g-1T` | hostname via `hostnamectl`; a repeat run without `host=` keeps the current name. Recorded for cloud-init so a provider's `/etc/hosts` rewrite at boot keeps it |
| `time=REGION/CITY` | `Asia/Manila` | timezone; a repeat run without `time=` keeps the current zone |
| `auto_updates=on\|off` | `off` | unattended-upgrades and the daily build refresh; see below |
| (automatic) server type | detected each run | a dedicated host gets the `performance` governor and deeper backlogs; PHP workers per CPU follow the host (see the PHP table) |
| (automatic) swap | half of RAM, 1–8 GiB (4 on a VPS) | a `/swapfile` only when total swap is below the target |
| (automatic) CPU mitigations | always off | `mitigations=off` in a managed GRUB drop-in, effective at the next reboot |

**Mitigations are now always off.** The option became automatic: every `--basic` and `--optimize` writes the drop-in, sourced after provider drop-ins, and checks the generated boot menu really carries it. It is measured (guest-cache hits +14–25 %, PHP tiers +5–15 % on the test host) and it is also a real trade: it removes the kernel's protection between local processes. That suits single-tenant hosts administered with SSH keys only, which is what the script is for. `--purge basic` restores the distribution default. The kernel's page zeroing (`init_on_alloc`) stays on: turning it off was measured and gained nothing ([no gain on a forum](/posts/init-on-alloc-off-no-gain/)).

**Automatic updates are off by default.** With `auto_updates=off` nothing patches the host on its own: unattended-upgrades is disabled and the daily build refresh only retries a failed CPU-change rebuild and runs the PGO and BOLT passes a serving build still lacks. The intended routine is a regular `--optimize`, which upgrades the apt packages and rebuilds stale source builds. `auto_updates=on` (recorded as `AUTO_UPDATES=1`) turns both updaters back on for hosts without a maintenance routine. Every `--basic`, `--optimize` and `--domain` run converges the host to the recorded choice.

What else `--basic` does: a resolver drop-in (`8.8.8.8`, `1.1.1.1`), the apt mirror failover and a full package upgrade, the OS profile (sysctls, limits, governor, THP `madvise`, I/O udev rules), a root crontab (nightly `www-data` ownership repair of `/var/www`, which skips logs and `wp-config.php`; Cloudflare IP refresh; nightly MariaDB backup; monthly `mariadb-check -a`; wp-cron; XenForo's `xf:run-jobs` every minute), and UFW with deny in, `ufw limit` on every SSH port and 80/443 open. Originals are recorded under `/var/lib/setup.sh` for `--purge basic`.

It changes hostname, resolver, sysctls, limits, firewall and timezone. The repository's advice to test it on a disposable server first is not boilerplate.

## Source builds

nginx, PHP (FPM and CLI) and Valkey are always compiled from their upstream releases. Every build:

- compiles at `-O3 -march=native` with clang from apt.llvm.org, Ubuntu's hardening flags (stack protector, stack-clash probes, `_FORTIFY_SOURCE=3`, CET, full RELRO), link-time optimisation and LLVM BOLT;
- links only glibc from Ubuntu (nginx also libstdc++ for AWS-LC); every other library is compiled in statically;
- contains only what the host's applications use;
- runs from its own root under `/usr/local/lib/setup-*` through its own unit in `/etc/systemd/system`.

| Component | Built from | Unit |
|---|---|---|
| nginx | nginx.org mainline, AWS-LC, PCRE2 (JIT), zlib-ng, Brotli | `nginx.service` |
| PHP X.Y | php.net release (8.1 and newer), FPM and CLI from one tree, static extensions, mimalloc | `phpX.Y-fpm.service` |
| Valkey | newest GitHub release, bundled jemalloc and Lua, no TLS | `valkey-server.service` |

Measured against the distribution packages on the same host, the compiled PHP served XenForo and WordPress pages 6.5–11 % faster, cached pages 2–12 % faster (measured on Angie, before the switch to nginx, with the same build recipe), and Valkey 0–3 % faster (which barely matters: Valkey is about 0.3 % of a page's CPU).

MariaDB and Elasticsearch stay apt packages. Centrifugo is the upstream static Go binary: there is no library to trim and no `-march` to gain from ([why](/posts/centrifugo-release-binary-or-source-build/)).

### Supply chain

Compiling from source moves trust from Ubuntu's archive to each upstream, so each download is verified against what its project publishes:

| Download | Verification |
|---|---|
| nginx | PGP signature against pinned nginx.org key fingerprints, fail closed |
| PHP | php.net's SHA-256, with the GitHub tag snapshot as second source; never an RC |
| Valkey | the SHA-256 in the valkey-hashes repository |
| Centrifugo | `checksums.txt` and GitHub's recorded asset digest must both match; cosign when installed |
| LLVM | apt.llvm.org with its key checked by fingerprint, pinned below Ubuntu's packages |
| Libraries | published hashes where they exist, otherwise pinned on first download |

Every download has a second source, and the project's own mirror ([setup-build-sources](https://github.com/droplinxuser/setup-build-sources)) is the last one; a file from it must still match an upstream or first-use hash, or, when neither exists, the mirror's own `SHA256SUMS`.

### When builds run

| Event | What happens |
|---|---|
| Install | build, verify, then activate, in the order nginx, PHP, Valkey. A failure stops the install with the log path; nothing is half-installed |
| `--optimize` | rebuilds a component whose release, recipe, CPU or extension set is stale, runs PHP's PGO pass when due, then BOLTs from live traffic. The running binary serves until the new one passed its checks |
| Daily refresh timer | with `AUTO_UPDATES=1`, rebuilds when a newer release appears; otherwise only finishes passes a serving build still lacks |
| CPU change | the service stays down until its native rebuild finishes, by design |

Swaps are graceful where the server allows it: nginx uses its in-place binary upgrade (USR2, WINCH, QUIT) and puts the previous binary back if the new master does not answer within 10 s; PHP-FPM restarts in about a second; Valkey restarts once, saving and reloading its snapshot.

**CPU change.** Each build records a CPU fingerprint. When a unit starts on a CPU that does not match, its `ExecStartPre` starts a rebuild chain and fails: nginx, then PHP, then Valkey are rebuilt offline from the recorded versions and the cached sources in `/var/cache/setup-*-build`, and each service starts as soon as its own rebuild passes. There is deliberately no generic fallback binary. This is why the README says never to delete those cache directories.

One lock serialises every build; build units run at nice 10 with idle I/O and `OOMScoreAdjust=900`, so the OOM killer takes the compiler, not MariaDB. Each build has a root-only tool for manual control (`status`, `check`, `build`, `activate`, `bolt`, and for PHP `pgo`).

## Small hosts: the 4 GB rule

A clang/ThinLTO build, the LLVM toolchain and the services do not fit beside MariaDB on a 1–2 GB host, and a CPU change keeps a service down until its rebuild finishes, so an out-of-memory build would leave the site down. Below a `MemTotal` of 3500 MB (a 4 GB VM reports about 3.7–3.9 GiB):

- installs accept only nginx, `--basic`, `--others` and `--domain` with `app=basic`, `node` or `pingvin`; `--php`, `--valkey`, `--mariadb`, `--elastic` and PHP domains are refused before anything changes;
- `--optimize` tunes nginx and leaves an existing PHP or Valkey alone, with a report line.

## nginx

`--nginx [anubis=on|off]` builds nginx.org mainline, deploys the configuration tree from a **separate repository** ([server-configs-nginx](https://github.com/droplinxuser/server-configs-nginx), branch `main`) to `/etc/nginx`, applies the hardware profile and starts `nginx.service`. `CONFIG_SOURCE_DIR=/path` uses a local checkout; `CONFIG_REPO_URL`/`CONFIG_REPO_REF` select a fork or branch. A distro nginx that is not serving is backed up and removed first; one that is serving makes the install refuse.

**Only the modules the tree uses are built**: SSL, HTTP/2, realip, stub_status, threads, dynamic Brotli, `limit_req`, `auth_basic` and `auth_request`. HTTP/3, mail, stream, `gzip_static`, `brotli_static`, `limit_conn`, `sub_filter` and the rest are left out ([removing HTTP/3 cost nothing](/posts/removing-http3-from-nginx-cost-nothing/)). An operator directive of a left-out module that only transforms responses is commented out with a `# setup-nginx-build-off:` marker and reported; `nginx-build.sh restore` puts it back. Access-control and content-handler directives are never commented out, because a location without its handler would serve its root as static files.

**The server does not name itself.** The source is patched so there is no default `Server` header and no `nginx` line on error pages, and the verify step checks a live 404 and 502 for the string.

**One neutral error page is compiled in** for 401, 403, 404, 500, 502, 503 and 504: about 1.3 KB, no branding, no external requests, pre-gzipped at build time. 502 and 504 go out as 503 so Cloudflare passes the origin's page through instead of replacing it. Since 1.22.46 an HTML 404 that XenForo, WordPress or Chevereto renders through PHP is answered with the same page; JSON, XML, POSTs and API errors pass through, and `set $setup_app_404 off;` keeps an application's own page ([one error page, compiled into nginx](/posts/one-error-page-compiled-into-nginx/)).

**Compression** is dynamic gzip (level 4, 3 on hosts with two CPUs or fewer) and Brotli (level 1) on every response; there is no zstd because Cloudflare asks origins for `br, gzip` only. Guest-cache locations turn off per-hit AIO; Brotli needs no switch there, because nginx never re-compresses a body that already carries a `Content-Encoding`.

Guest caches for XenForo, WordPress and Chevereto report their state in one `X-Cache-Status` header (`HIT`, `MISS`, `BYPASS`, `EXPIRED`). The XenForo cache never forwards `Set-Cookie`, so one visitor's CSRF cookie is not replayed to the next ([guest cache and CSRF](/posts/guest-cache-csrf-and-a-403-404-limiter/)).

**Rate limits** in the tree cover logins, registration, password resets, XenForo search (POST and, since 1.22.57, GET) and the contact form at 20 a minute per address after a burst of 10, plus a separate limiter for repeated 403/404 answers. Loopback is exempt and IPv6 is keyed per /64. Behind Cloudflare they key on the visitor only because the real-IP list in `http.d/cloudflare.conf` is generated and refreshed daily.

An upstream that a deployed vhost still references but the canonical tree no longer defines is preserved in `http.d/zz-setup-preserved-upstreams.conf` instead of letting `nginx -t` fail with "host not found in upstream".

### Anubis, optionally

`--nginx anubis=on` or `--optimize anubis=on` puts a proof-of-work challenge in front of PHP pages nginx cannot serve from its cache: XenForo, WordPress, Chevereto and generic PHP sites. Static files, guest-cache hits, WebSockets, loopback and the verified crawler ranges of Google, Bing, Apple and DuckDuckGo are never counted. Anyone else gets four uncached PHP requests a minute before the fifth is challenged; solving it sets a signed cookie valid 7 days.

Anubis is compiled on each host from a trimmed fork with a temporary Go toolchain, listens only on a Unix socket and has no network access at all. If it is down, nginx serves without the check but rate-limited ([closing the fail-open path](/posts/closing-the-anubis-fail-open-path-at-no-cost/)). `anubis=off` removes the gate, unit, binary, key and caches.

## PHP-FPM

| Option | Default | Effect |
|---|---|---|
| `ver=X.Y` | the newest series php.net has released | series to build, 8.1 or newer; never an RC |
| `ext=LIST` | none | extra extensions on top of the per-application set; `-NAME` drops one, `none` clears. Recorded as `PHP_EXT_EXTRA` |

**The build carries exactly the host's extension set**: a base set, plus the set of every application found in the vhost roots and `/var/www`, plus anything added with `ext=`. XenForo gets `gmp` and `sodium` (push notifications and passkeys need them), `redis`/`igbinary` only when `config.php` selects a Redis cache, and every `php-ext/*` an installed add-on requires. Composer projects get the `ext-*` their `composer.json` requires. Detection only adds: an unmounted volume or a scan timeout never shrinks a live build. There is no ImageMagick unless asked for, and no `intl` unless asked for or a Composer project's own code calls it (`NumberFormatter`, `Collator`, `grapheme_*`). A bare `--php` on an empty host gets the union of the WordPress, XenForo and Chevereto sets, so a site dropped in later does not answer 500.

**The binary is the optimised part.** Every library PHP links (OpenSSL, PCRE2, zlib-ng, libxml2, curl, the image libraries, SQLite, ICU only for `intl`) is compiled statically with ThinLTO, and the allocator is a static **mimalloc** (3–4 % faster uncached pages, half the FPM RSS under load). php-fpm is then rebuilt with **PGO** from a profile recorded on the host: a temporary instrumented php-fpm behind a temporary nginx on 127.0.0.1 replays the guest-cache keys real visitors produced and crawls the rest of each site's guest pages for about 3 minutes, GET only, no cookies, no logins, never a protected site. The instrumented binary never serves visitors. Where the CPU has branch records, BOLT then rewrites php-fpm from live traffic. Measured: PGO gave +6–8 % on an EPYC without LBR, and PGO+BOLT +7–10 % on the Xeon. The CLI is never profiled or BOLTed (it runs cron jobs, and a profile made it slower).

A candidate must start without warnings, list exactly the expected modules per SAPI, and pass `php-fpm -t` against the live pool before it replaces the running build.

The pool is always `pm = static`. The worker count is logical CPUs × a factor chosen by storage and topology, now the same on install and `--optimize` (`SETUP_PHP_WORKERS_PER_CPU` is ignored since 1.22.57):

| Situation | Workers per CPU |
|---|---|
| Local MariaDB on flash | 1.0 |
| Shared/virtual CPU, or a remote database | 1.5 |
| Spinning disks | 2.0 |

That is capped by the shared-memory plan (at most RAM/2 at 96 MB per worker, 512 maximum), and a pool sized by hand is normalised to it ([how many workers](/posts/how-many-php-fpm-workers-for-xenforo/)). `pm.max_requests` is threads × 1024, `request_terminate_timeout` 300 s, slow log at 10 s, and the unit has `LimitNOFILE=524288`, `UMask=0027` and `KillSignal=SIGQUIT` so a restart closes persistent MariaDB connections gracefully.

`php.ini` gets `memory_limit` 256–512M, OPcache 128–512 MB on huge pages, `enable_file_override`, `validate_timestamps` with a 60 s revalidate (a deploy needs no reload), a 4–16 MB realpath cache, uploads at 100M, and JIT **always tracing** with the buffer at OPcache/8 ([JIT modes on XenForo](/posts/php-8-5-jit-modes-on-xenforo/)). For WordPress and Chevereto roots PHP gzips the page itself so the guest cache stores it compressed.

**XenForo member pages are compressed by nginx, not XenForo.** The uncached handler gives PHP an empty `Accept-Encoding`, so XenForo's level-9 gzip (12 % of php-fpm CPU on a thread page) never runs in a worker ([who compresses a logged-in page](/posts/who-compresses-a-logged-in-xenforo-page/)).

The nginx tuning step also repairs PHP handling: `fastcgi_param PATH_TRANSLATED` in every `h5bp/php*.conf`, and it comments out per-request `PHP_ADMIN_VALUE open_basedir` in those files and in the `conf.d` vhosts, because PHP-FPM caches admin values per worker and one vhost's setting otherwise leaks onto every other vhost in the shared pool.

## MariaDB

| Option | Default | Effect |
|---|---|---|
| `user=U` | required | admin user for `localhost`, `127.0.0.1` and `::1` (needed with `skip_name_resolve`) |
| `pass=P` | required | also written to `/etc/mysqlbkup.cnf`, mode 600 |
| `size=auto\|4gb` | auto | buffer pool = live data+index +5 %, 128 MB minimum, within the shared memory plan |
| `bind=ADDR[,ADDR...]` | `127.0.0.1` | loopback by default; TCP 3306 is never opened in the firewall |

The interesting part is still `size=auto`. It measures the live data, so an empty database gets 128 MB and a database that grew gets a larger pool, and a pool more than one step above its target is shrunk online. Since 1.22.22 the whole database fits whenever RAM allows, instead of being capped at half of RAM on a host with other services. Run `--optimize` again after a large `sql=` import: the plan is re-measured, not guessed.

The hardware profile sets the redo log to a quarter of the pool, capped at 4 GB, with a 256 MB floor when the data directory has room for it (4 GB free) ([why the floor](/posts/mariadb-redo-log-floor-for-small-databases/)), I/O capacity by disk and host class, `pool-of-threads`, `max_connections` from the PHP pool, table caches, temp tables, O_DIRECT, and `flush_log_at_trx_commit=2` (up to about a second of commits lost on an OS crash; a later-sorting drop-in restores full durability). The **query cache is back on** by default: XenForo pages that reach PHP are 8–9 % faster with it on the test board ([re-checked](/posts/mariadb-query-cache-recheck/)).

Two things it now does to schemas' *engines*, not their structure:

- **MyISAM, Aria and MEMORY tables move to InnoDB** online, one at a time, on every `--optimize`. Table-level locks held guest pages for 3–8 s on a live XenForo origin; after the move, requests over 1 s went to zero. FULLTEXT tables (except XenForo's search index), tables above 256 MB and MERGE schemas are listed for the operator instead. Each `ALTER` waits at most 2 s for its lock, so a busy table is retried next run instead of stalling the site.
- **Full-text caches** are sized from XenForo's search index when MySQL search is in use.

Generated files are checked with `mariadbd --help --verbose` before any restart, dynamic changes go through `SET GLOBAL` without a restart, and a restart pauses nginx and PHP first. The install also adds `mysqltuner.pl` and the [mysqlbackup](https://github.com/droplinxuser/mysqlbackup) utility (7 nightly dumps per database, a failed dump never replaces a good one). `innodb_snapshot_isolation = 0` keeps XenForo clear of MariaDB error 1020.

## Valkey

| Option | Default | Effect |
|---|---|---|
| `ram=SIZE` | data +20 %, 128 MB minimum | `maxmemory`; an explicit value is used verbatim |
| `policy=NAME` | `allkeys-lru` | `maxmemory-policy`; `noeviction` was removed |

Valkey is **socket-only** (`port 0`) at `/run/valkey/valkey.sock`, with `www-data` in the `valkey` group. `--optimize` moves the TCP users it knows to the socket itself (WordPress Redis Object Cache, XenForo, Chevereto, PHP sessions, Pingvin Share), backing up and checking each file; anything it cannot move keeps TCP open with a warning naming the cause.

Persistence changed too: the cache now keeps **RDB snapshots** (`save 300 1`, `appendonly no`), so cache and sessions survive clean restarts, reboots and rebuilds. After a crash or power loss the snapshot is set aside and the cache starts empty, so stale entries never contradict the database. A run restarts Valkey at most once, folding a config change and a new build into the BOLT swap ([one restart per run](/posts/one-valkey-restart-per-run/)). Runtime values go through `CONFIG SET`. `maxclients` is PHP workers × 4 + 2000, kept between 10,000 and 100,000.

With `redis-server` installed, `--valkey` is skipped with a warning and `--optimize` reserves its memory without tuning it.

## Elasticsearch

`--elastic [host=] [ram=]`. Defaults to `localhost` and an `auto` heap: index store/4 rounded to 512 MB, between 512 MB and 25 % of RAM, 31 GB ceiling.

Managed: Elastic 9.x, single-node discovery, X-Pack security off (keep it off only on loopback), `bootstrap.memory_lock`, machine learning off, thread pools from the CPUs, a 200 MB content limit, `vm.max_map_count`, and, when the index fits in the memory plan, `index.store.preload: ["*"]`. It fixes the yellow health a single node reports because of unassigned replicas, and the memory plan books the JVM's off-heap ceiling, not only the heap.

## Centrifugo

`--centrifugo` installs Centrifugo v6 for the USS Accelerator XenForo add-on (live posts, typing, presence). It runs standalone on any host with setup.sh's nginx, or with `--basic --nginx ...` on a fresh install.

| Option | Default | Effect |
|---|---|---|
| `domain=auto\|NAME[,NAME]` | auto | allowed browser origins; `auto` reads the 443 blocks of every vhost whose board has the add-on |
| `prefix=xf[,xf2]` | `xf` | channel namespaces per board |
| `conns=auto\|N` | 1 per MB of RAM, 2000–10000 | expected member sockets; sizes file limits, memory and nginx's connection table, never caps members |
| `version=pin\|6.X.Y\|latest` | pin | the release to run |
| `xf=auto\|off`, `nginx=auto\|off` | auto | write the add-on's `config.php` block and the vhost WebSocket include, or print them |
| `rotate=secret\|apikey` | | one-shot secret rotation |

It listens on loopback only (WebSocket on 8000, API on 8001), checks its own listeners after every start, and runs in a hardened unit with no egress (`systemd-analyze security` 1.1). Secrets are generated once into `/etc/centrifugo/secrets.env` and are never accepted on the command line. nginx proxies exactly one location, `/connection/websocket`, and the install ends with a handshake test: the real `Origin` must upgrade and a foreign one must be refused. A repeat run with the same options changes no byte and restarts nothing; a new secret is a SIGHUP, so open sockets survive ([what open WebSockets cost](/posts/what-open-websockets-cost-a-xenforo-server/)).

## Others and domains

`--others` takes one or more of `smartmon`, `nvme`, `gif`, `nodejs`, `sysstat`, or `all`. Node.js comes from NodeSource with the major pinned by `SETUP_NODE_MAJOR` (default 26); an installed major is never switched silently, because the native-addon ABI changes.

`--domain` is standalone but needs nginx (and MariaDB when `db=` is given), can be repeated, and supports these vhost templates: `basic`, `xf`, `wordpress`, `flarum`, `pingvin`, `chevereto`, `polr`, `lychee`, `shlink`, `sfs`, `php`, `node`. A PHP app adds its extension set to the build, rebuilding PHP first if the set grows.

It creates the document root (`/var/www/<domain>/public`), a self-signed certificate under `/etc/nginx/ssl/<domain>/` for Cloudflare *Full* mode, and a vhost tested with `nginx -t`. Existing vhosts and databases are preserved, and application code is not installed. A dump import (`.sql`, `.gz`, `.xz`, `.zst`, `.bz2`) runs only into an empty database, and a dump carrying its own `CREATE DATABASE`/`USE` for another schema is refused before anything loads.

A domain install ends with the same tuning pass `--optimize` performs, because a new vhost changes the plan: PHP worker cap, OPcache file budget, guest cache, cron entries. `SETUP_DOMAIN_OPTIMIZE=0` skips it for deploy scripts that copy code afterwards.

## The security pass

Every `--basic` and `--optimize` run includes hardening aimed at the web root:

- **WordPress:** `wp-config.php` owned `root:www-data` at mode 640, `DISALLOW_FILE_EDIT` and `DISALLOW_FILE_MODS`, `DISABLE_WP_CRON` with a managed cron entry, `WP_DEBUG_DISPLAY=false`, `FORCE_SSL_ADMIN`, placeholder salts replaced, and a globally privileged `DB_USER` replaced by a new user limited to the site's own database (`SETUP_WP_DB_SPLIT=0` keeps the original).
- **Malware:** known webshells quarantined under `/var/lib/setup-quarantine/`; suspicious admins, risky plugins, world-writable files and oversized archives reported.
- **APT:** every third-party repository pinned to its own `signed-by` keyring, and the packaged nginx and Valkey pinned out so an apt upgrade cannot put a package binary under the source builds' units.
- **Audit:** reports SSH password authentication, public 80/443 and a non-loopback Elasticsearch.

A **service watchdog** (on by default) restarts nginx, PHP-FPM, Valkey, MariaDB, Elasticsearch, Centrifugo or Anubis (the last two when setup.sh installed them) when a unit has failed or is up but hung, with a cheap liveness probe per service, at most 3 restarts per unit per hour, and never while setup.sh or a build is running. `SETUP_SERVICE_WATCHDOG=0` removes it for hosts with their own monitoring.

SSH hardening, brute-force protection and origin-only firewalling are still left to the operator on purpose. They depend on how a host is reached (bastion, VPN, provider firewall), and a script guessing wrong there locks people out.

## `--optimize`, and parity with install

`--optimize` works on 22.04, 24.04 and 26.04. It **never installs, starts or purges a managed service**, and never touches swap. In order:

0. **apt mirror failover and a full OS package upgrade** (`update`, `upgrade`, `dist-upgrade`, `autoremove --purge`), non-interactive, keeping local config changes. Nothing is restarted by the run; services still on an upgraded library are listed, with a reboot notice when the kernel changed. `SETUP_OPTIMIZE_APT=0` skips it.
1. **Source builds** that are stale are rebuilt while the running binary serves, then PGO and BOLT passes run where due.
2. **OS profile** and the security pass.
3. **nginx**: the tree is synced from the config repository and tested; the service is reloaded **once, and only when the tree digest changed**. A failed sync or test restores the previous tree.
4. **PHP-FPM** pools normalised to the hardware rule; a TCP pool is moved to the socket.
5. **MariaDB, Valkey and Elasticsearch** from one shared 80 %-of-RAM plan: live data funded first, PHP sized from the remainder, and online changes preferred to restarts.
6. **Audit** of application configs with exact snippets to apply; managed cron rewritten.
7. **Verification** of every listener and recent journal errors, into `/var/log/setup-optimize-<timestamp>.md`.

A tuner that fails is marked FAILED in the report and rolled back, the run continues with the next service, and the exit code is non-zero.

For Cloudflare-proxied sites (SSL mode *Full*), it can move a vhost off certbot to the host's self-signed pair. That only happens when every name in the server block is an exact host name resolving solely to Cloudflare. The change is then proven by a probe that must echo fresh digits through Cloudflare; a cached answer, a challenge or a 526 is not proof, and without proof the vhost is restored byte for byte.

**`--optimize` always recomputes the whole profile from the hardware.** Every recorded tuning override is moved to `/tmp` and tuning environment variables are ignored with a warning, so two servers with the same hardware get the same profile. Since 1.22.57 a fresh install ignores the same variables, so install and the first `--optimize` agree. Feature choices are kept: `AUTO_UPDATES`, `ANUBIS`, `PHP_EXT_EXTRA`, the Centrifugo options, the WordPress and XenForo toggles.

The property that makes this trustworthy is still a test, not a promise: **a fresh install followed by `--optimize` produces the same configuration, byte-for-byte**, and a repeat `--optimize` with unchanged files and current builds reloads and restarts nothing. That catches ordering, whitespace, file-mode and include-order differences a human would miss, and it means "install, then optimize" is a safe way to learn the script.

## `--upgrade-php`

`--upgrade-php=X.Y` switches to any series php.net has released from 8.1 on, newer or older. It is standalone, refused below the 4 GB class, and cannot be combined with other modes. With source builds the order became simpler and the downtime shorter:

1. **Application check.** WordPress, XenForo and Chevereto roots are detected and every hard requirement is checked against the extension set the target will be built with. If a site would lose an extension, it stops before anything changes. `SETUP_PHP_ALLOW_MISSING_EXT=1` accepts the loss explicitly.
2. **Build** the target (FPM and CLI) while the current version keeps serving.
3. **Layout** `/etc/php/X.Y` from the current pools, operator `conf.d` files and the managed settings; `php-fpm -t` must pass clean.
4. **Handover** on the same socket, about a second without PHP; the shared tuner runs and nginx reloads.
5. **Verify** units, pool listeners, OPcache and an HTTP probe of every PHP vhost that answered before. A hard failure rolls back PHP **and** nginx (since 1.22.57).
6. **Keep one rollback**: the previous build and `/etc/php` tree stay, so `--upgrade-php=OLD` switches back.

The report lands in `/var/log/setup-php-upgrade-<timestamp>.md`; PGO and BOLT for the new version follow on the next `--optimize`.

## Maintenance

| Command | Behavior |
|---|---|
| `--diagnostics` | one mode-600 `diagnostics.log`: hardware, network, sysctls, units, per-service config and runtime stats, a builds section (versions, CPU match, last logs), file-descriptor limits, certificates, slow/error logs, UFW, SSH, cron. Read-only, credentials redacted |
| `--restart-all [--dry-run]` | stops nginx and PHP-FPM, restarts Valkey, Centrifugo, Elasticsearch and MariaDB with readiness waits, then starts PHP-FPM and nginx. Only units that were active are touched |
| `--purge [TARGET...]` | stops and disables the selected services, removes the source builds and the units setup.sh made |

`--purge` targets are `all` (default), `basic`, `nginx`, `php`, `mariadb`, `valkey`, `centrifugo`, `elastic`, `others`. No package, database, certificate, configuration or log is deleted: `/etc/nginx`, `/etc/php`, `/var/lib/valkey`, Centrifugo's secrets and all data stay. `basic` restores the recorded hostname line, timezone, DNS, every sysctl the profile wrote, limits, the pre-install governor, the unattended-upgrades state and UFW state, while leaving SSH rules and `/swapfile` alone.

That is the whole point of the recorded state in `/var/lib/setup.sh`: restore means *restore what was there*, not *assume the default*.

## Tuning pins and environment overrides

The overrides are now split in two, and the split is the important part:

**Feature choices** are recorded in `/etc/default/setup-tuning` and survive `--optimize`:

| Example | Effect |
|---|---|
| `SETUP_AUTO_UPDATES=1` | unattended-upgrades and the build refresh on |
| `SETUP_ANUBIS=1` | the Anubis gate on |
| `SETUP_MARIADB_QUERY_CACHE=0` | query cache off |
| `SETUP_XF_JOB_CRON=0` | no managed XenForo job-runner cron entry |
| `SETUP_CF_SELF_SIGNED=0` | leave certbot vhosts alone |
| `SETUP_PHP_PGO=0` | build php-fpm without PGO |
| `SETUP_SERVICE_WATCHDOG=0` | no service watchdog |

**Tuning variables** (`SETUP_PHP_WORKERS_PER_CPU`, `SETUP_BROTLI_LEVEL`, `SETUP_MARIADB_IO_CAPACITY`, `SETUP_TCP_CC`, `SETUP_QDISC`, `SETUP_STORAGE_CLASS`, `SETUP_NGINX_COMPRESSION`) are ignored and reported by both install and `--optimize`: the profile comes from the hardware. One-run build switches (`SETUP_*_BUILD_BOLT=0`, `SETUP_PHP_BUILD_PGO=0`, `SETUP_BUILD_JOBS`) apply to the run that sets them.

Hand-editing the generated files does neither; the next `--optimize` will quietly correct you. Operator files beside the managed ones (extra PHP `.ini` files and pools, nginx `custom.d`, third-party sysctl drop-ins, a later-sorting MariaDB drop-in) are preserved.

## Upgrading from 1.21

The one-time migration from Angie, Sury PHP and packaged Valkey/Redis to the compiled builds shipped in v1.22.35 and was then removed (14,000 lines of it). Migrate a 1.21 host with that tag first:

```bash
git checkout v1.22.35
sudo bash setup.sh --optimize
git checkout main
```

Every mode except `--purge`, `--diagnostics`, `--help` and `--version` checks for a 1.21 state first and refuses, changing nothing, if it finds one. The migration's lessons are in [moving servers off Sury and Angie](/posts/migrating-sury-php-hosts-to-source-builds/).

## Testing

The repository tests the claims, not just the code:

- `tests/test-tuning.sh` (no root) and `tests/unit/t-*.sh` cover tuning helpers, the memory plan, config repairs, rollback, the build tools, Centrifugo and the 4 GB rule.
- `tests/test-dry-run-matrix.sh` runs every flag, app type, purge mode and representative invalid input through `--dry-run`.
- CI runs both plus `shellcheck` and a check that no tracked file leaks a public IP address.
- `tests/deploy-audit/` captures a host or the managed config before and after, which is how install/`--optimize` parity is checked.
- `tests/stress-site/` deploys a synthetic full stack and drives it with local and remote load harnesses, with security and guest-cache cookie suites; `tests/bench-php-matrix/` holds the XenForo PHP 8.1–8.6 matrix. Every release is A/B-measured there before it ships ([the 1.22.57 run](/posts/setup-script-1-22-57-release-ab/)).

`tools/fleet-update.sh` packages a safe rollout for one host: non-interactive apt, a free-space check, a fresh checkout, the dry run, then the real `--optimize` as a transient unit so a dropped SSH session cannot interrupt a build.

## Files and state

| Path | Purpose |
|---|---|
| `/run/setup.sh.lock`, `/run/setup-build.lock` | run lock; build lock |
| `/var/lib/setup.sh/` | originals for `--purge basic`, package-origin markers, explicit options |
| `/etc/default/setup-tuning` | host facts and feature choices kept across runs |
| `/usr/local/lib/setup-nginx/`, `setup-php/X.Y/`, `setup-valkey/`, `setup-centrifugo/` | the builds, their `build.info`, logs and control tools |
| `/var/cache/setup-*-build` | cached sources for the offline CPU-change rebuild; keep them |
| `/etc/nginx/` | nginx tree, vhosts, certificates, managed maps |
| `/etc/php/<ver>/fpm/…` | `zz-setup-optimize.ini`, `custom_dan.ini`, `pool.d/www.conf`; `/etc/php/setup-active` |
| `/etc/mysql/mariadb.conf.d/` | `50-server.cnf` base block, `99-setup-optimize.cnf` profile |
| `/etc/valkey/valkey.conf`, `/run/valkey/valkey.sock` | cache config and socket |
| `/etc/centrifugo/` | secrets (0600) and config |
| `/var/www/logs/<service>/` | one rotated log tree for every service |
| `/var/log/setup-optimize-*.md`, `diagnostics.log`, `setup_*.log` | reports and run logs |

Credentials are never stored in the repository. The MariaDB password is written only to `/etc/mysqlbkup.cnf` on the target host; Centrifugo's secrets only to files on the host: `/etc/centrifugo/secrets.env` (0600), `/etc/centrifugo/config.json` (0640, readable by the Centrifugo service), `/root/centrifugo-credentials.txt` (0600, the values an admin types into the XenForo ACP) and the managed block in each add-on board's `src/config.php`.

## Adopting it on a host you already have

You do not need a fresh machine:

1. `--diagnostics` and read the drift section.
2. `--optimize --dry-run` and check the plan, including the build plan, against what you expect.
3. Make sure there is 6 GB free on `/var/cache`: the first `--optimize` on a packaged host compiles.
4. `--optimize` in a window, then `--diagnostics` again.
5. Keep the run log with the change ticket.

If a value is wrong for your workload, change the hardware assumption or record a feature choice, rather than editing generated files that the next run will rewrite.

## What it does not do

- It is **not** a configuration-management system: no agent, no inventory, no central state. The unit of truth is the repository plus `/var/lib/setup.sh` and the builds' `build.info` on the host.
- It does **not** alter application schemas: no `ADD INDEX`, no column change, no data change on a forum or CMS database. It changes table *engines* to InnoDB, and the README documents measured fixes deliberately left to the operator, such as a covering index for the XenForo Media Gallery count query.
- It does **not** patch a host on its own by default. With automatic updates off, a regular `--optimize` is the update routine.
- It does **not** replace monitoring. The watchdog restarts a dead service; it does not tell you why. A host tuned correctly in March can be wrong in June because someone edited one file; `--diagnostics` finds that when you run it, and a periodic run is what turns it into a policy.

Within those limits, the design goal has not changed: any run, on any supported host, leaves a state you can describe, repeat and undo, now down to the compiler flags of the binaries that serve it.
