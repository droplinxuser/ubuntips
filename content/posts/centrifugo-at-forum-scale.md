---
title: "Centrifugo at forum scale, loopback only"
date: 2026-12-02T19:05:00+08:00
description: "My setup script now installs Centrifugo, the realtime server my XenForo add-on uses for live posts, typing and presence. It is a verified release binary on loopback, in a unit that scores 1.1 in systemd-analyze, behind one exact nginx location with small tunnel buffers. A load test to 10,000 sockets set the defaults, and a run to 50,000 showed why the old default was wrong."
tags: ["xenforo", "nginx", "systemd", "security", "hardening", "performance", "benchmark"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles almost everything it installs. Release 1.22.48 adds a deliberate exception: `setup.sh --centrifugo` installs Centrifugo v6, the realtime server behind my XenForo add-on's live features (new posts appearing in a thread, typing indicators, presence, conversation pushes). This post covers what the command sets up, the load test that decided its defaults, and the bugs the first live run found.

## Why a release binary and not a source build

Centrifugo is a static Go binary. Everything else the script compiles is C or C++, where my build flags, LTO and BOLT make a measured difference. A Go build would need its own toolchain and its own PGO pipeline, and I have no number showing it would pay. My rule for a new default is [at least 2 % faster somewhere and slower nowhere](/posts/setup-script-1-22-5-before-and-after/), so a source build comes back only if an A/B shows that much.

Taking someone else's binary means verifying it properly, and the check fails closed:

- The tarball must match both the release's `checksums.txt` and the digest GitHub recorded for the asset, and `checksums.txt` must match GitHub's digest of it.
- If cosign v3 or later is already installed, it verifies the Sigstore bundle too.
- Without GitHub's API, only a hash this host recorded on an earlier run is accepted. The project mirror is the last source and goes through the same checks.
- Only the `centrifugo` member is extracted, and it must be a regular file that reports the expected version.
- The version is pinned to 6.10.4, the one the add-on was tested with. `version=latest` follows the newest 6.x, and a v5 or v7 is refused.

A new binary goes live only after it accepts the live configuration (`centrifugo checkconfig`) and answers `/health` after its restart. Otherwise the previous binary comes back.

## Loopback only, in a tight unit

Centrifugo listens on loopback only: port 8000 for the client WebSocket, port 8001 for the HTTP API and `/health`. No firewall rule is added and no new public port opens. After every start the script checks the process's listeners, and if it is bound anywhere else, the unit is stopped and the step fails. That includes a listener an operator override would have added.

The systemd unit runs it as its own system user with no capabilities, `ProtectSystem=strict` and no writable path (logs go to the journal). `IPAddressDeny=any` with only localhost allowed gives it no egress at all. `NoExecPaths=/` with only the binaries' directory executable, a syscall filter, `MemoryDenyWriteExecute`, `PrivateUsers` and `ProtectProc=invisible` finish it. `systemd-analyze security` rates it **1.1 ("OK")** on the Xeon E-2236 test host.

One hardening option is deliberately missing: `ProcSubset=pid`. Go sizes its listen backlog from `/proc/sys/net/core/somaxconn`, and without that file it quietly falls back to 128. On a forum where thousands of tabs reconnect at once after a restart, a backlog of 128 is a real limit.

The unit has no `ExecReload`. The script reloads with `systemctl kill --signal=HUP` aimed at the main process, which systemd delivers itself. If the signal can't be delivered, the change becomes one restart, never a reload that is reported but didn't happen.

## Secrets never touch the command line

The token secret and the API key are generated once with `openssl rand -hex 48` into a root-only file. The script parses that file and never sources it. It takes no secret as an option: `secret=` and `key=` are unknown options, and a mistyped one is masked in the run log. No secret is printed or put on any process's argv; the API key reaches `curl` on stdin. A root-only credentials file holds what the add-on's admin settings need, and only its path is ever printed.

`rotate=secret` makes a new token secret and keeps the old one valid for 24 hours and 5 minutes (the add-on's longest token lifetime plus a margin). That is a SIGHUP, so open sockets survive. `rotate=apikey` costs one restart.

## nginx: one exact location, small buffers

Browsers reach Centrifugo through the forum's own nginx, on the same origin. The script inserts one include, between markers, into the serving 443 block of each vhost whose board has the add-on. It defines a single exact location, `/connection/websocket`, GET only, with no access log. SSE, the other transports, `/api` and `/health` are never proxied; they fall through to XenForo's 404.

The include uses a lean tunnel profile with **8k buffers instead of 128k**. An upgraded connection holds one buffer per direction for its whole life, so the large buffers cost about 256 KB of nginx memory per member socket for nothing; realtime messages are small. Each changed vhost has to pass `nginx -t` before the single reload, and every file is put back on failure.

After wiring, a handshake through nginx on loopback has to give **101** for the forum's real `Origin` and **403** for a foreign one. A foreign origin that upgrades fails the step.

## XenForo and re-runs

The add-on reads its realtime settings from `src/config.php`, so the script writes them into a managed block in each add-on board's config.php. Every write passes `php -l` first and keeps the file's owner, mode and inode; removal is byte-exact. A setting the operator wrote outside the block is left alone, and the keys that differ are named, never their values. Switching realtime on in the admin panel stays manual.

Like the rest of the script, [a re-run changes nothing](/posts/one-idempotent-script/): same secrets, same bytes in every file, no restart, no reload. A change costs the cheapest action that applies it: nothing, a SIGHUP, or one restart for binary, unit and configuration together.

## The load test

The method, on the Xeon E-2236 test host:

- `setup.sh --centrifugo` with the memory engine, behind nginx with the 8k tunnel buffers
- N member sockets through nginx, each subscribed to one of 20 thread channels plus its own personal channel
- 100 thread publishes per second and 20 personal publishes per second for 60 s, sent through Centrifugo's internal API the way the add-on sends them
- the load generator on the same host

Every message was delivered (delivery ratio 1.0) and no socket dropped at any step.

| Sockets | Delivery p50 / p99 | Centrifugo RSS | nginx RSS | CPU Centrifugo / nginx |
|---:|---:|---:|---:|---:|
| 1,000 | 1.1 / 1.6 ms | +68 MB | +28 MB | 0.12 / 0.10 cores |
| 4,000 | 2.6 / 4.8 ms | +194 MB | +125 MB | 0.33 / 0.31 cores |
| 10,000 | 36 / 59 ms | +432 MB | +290 MB | 0.74 / 0.73 cores |

Centrifugo idles at 84 MB and grows about 43 KB per socket; nginx grows about 29 KB per tunnelled socket with the 8k buffers. Those two numbers became the memory plan: the script books 96 MB plus 72 KB per expected socket off the services' share, which is 800 MB for 10,000.

Delivery is in single milliseconds to 4,000 sockets. At 10,000 the p50 rises to 36 ms, which is still well inside what a reader notices for a new post appearing, and part of that is probably the load generator competing for the same CPUs.

## Why the default is 10,000, not 50,000

The first version of `conns=auto` planned 50,000 sockets on any host above 16 GB. On the test host that booked 1.2 GB of memory and sized nginx for 40,201 connections. A first ladder to 50,000 sockets delivered 99.995 % of messages, but at a **1.3 s p50**, with the load generator, nginx and Centrifugo all sharing the machine's 12 threads.

I suspect much of that number is the test rig rather than Centrifugo, but I didn't separate the two, and it made me ask the right question: how many sockets do my boards actually need? One socket is one open member tab, and guests never connect. My largest boards peak near 10,000 members online, and 3,000-4,000 is a normal day. Planning for 50,000 reserved memory those hosts will never use.

So `conns=auto` now plans **10,000 at most** (2,000 below the 4 GB memory class). The value sizes `LimitNOFILE`, the memory booking and nginx's connection table; it never caps members. `conns=N` plans more for a board that needs it. One node still tops out around 64k sockets either way, because each one is an nginx connection to port 8000 from the ephemeral port range.

## What the live test found

The unit tests passed before the first live run. The live run on a fresh XenForo 2.3.14 board found eight things they hadn't:

- **The first install failed.** The configuration was staged as `config.json.new`, and Centrifugo picks the format from the extension, so it refused it with "Unsupported Config Type". It's staged as `config.new.json` now, the warning carries `checkconfig`'s own message (secrets masked), and the unit-test stub refuses an unknown extension the way the binary does.
- **A failed first run left a unit that failed at every boot.** It was enabled before a configuration existed. It's now enabled at its first successful start.
- **The handshake probe hit the `www` redirect.** It took the first origin name, which belonged to the redirect block and answered 301. It now uses a name from the block that serves the forum.
- **nginx stayed sized for page traffic.** `worker_connections` only grew on a later `--optimize`. `--centrifugo` now ends with the same closing `--optimize` pass that `--domain` runs: 27,701 connections on the test host for 10,000 member sockets, since nginx holds two connections per WebSocket.
- **`conns=auto` planned 50,000.** Covered above.
- **The process showed up as `current`** in `ps`, `top` and the journal, because the unit ran it through a symlink of that name. The link is named `centrifugo` now, and an old `current` link is moved over on the next run.
- **Tests touched the real unit.** The daily build-refresh chain tests run every installed build tool, so on a host with Centrifugo they ran the real one: it fetched a release and rewrote the live unit file and binary link with test paths. Those tests now work inside their own temporary directory, and a run on such a host leaves both files untouched (checked).
- **Three other suites read the host's own Centrifugo.** They looked at its unit and build directory, so they failed on a host that runs it. They are self-contained now.

The final live checks: the forum's origin gets 101 through nginx and a foreign one 403, a POST to the WebSocket gets 403, `/connection/sse`, `/health` and `/api` never reach Centrifugo, and two re-runs changed no byte and restarted nothing.

## What I didn't measure

- **Memory engine vs Valkey.** Measured since, in [its own post](/posts/centrifugo-memory-or-valkey-engine/): the Valkey engine was not faster, so it was removed and Centrifugo keeps its in-process memory engine.
- **Release binary vs a source build.** Measured since, in [its own post](/posts/centrifugo-release-binary-or-source-build/): no difference beyond noise, so the verified release binary stays.
- **Forum page throughput with sockets open.** The gate for every change is that no page tier loses requests per second or p99. I haven't yet run the XenForo page tiers while thousands of sockets are open, so that gate is still open for this feature.
- **AMD.** Everything above is the Xeon. Nothing ran on the AMD EPYC 7401P (Zen 1) server.
- **Through Cloudflare or a proxy host.** The load test hit nginx on the origin. The Cloudflare zone needs WebSockets on, and a front proxy needs the same `/connection/websocket` pass-through, which the script does not add for you.

Installing it is `setup.sh --centrifugo` on a host that already runs the script's nginx. After that, `--optimize` keeps it planned and wired like everything else.
