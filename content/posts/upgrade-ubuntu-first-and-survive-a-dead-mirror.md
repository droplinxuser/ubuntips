---
title: "Upgrading Ubuntu before the build, and working around a dead mirror"
date: 2026-12-02T00:15:00+08:00
description: "My setup script now runs the full apt upgrade before it compiles anything, without restarting services, and uses apt's mirror+file: method so a mirror answering 503 gets skipped. The same week also removed about 11,000 lines of code and a slow walk through forum attachments."
tags: ["ubuntu", "apt", "nginx", "php", "xenforo"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx, PHP and Valkey from source on Ubuntu and tunes them to the hardware. Three small releases went out this week, 1.22.42 to 1.22.44, and each one came from something I saw happen on a real server.

## apt upgrade comes first now

Before running `--optimize`, I used to type the same line by hand on every server:

```bash
apt update -y && apt upgrade -y && apt dist-upgrade -y && apt autoremove --purge -y && apt autoclean -y && apt clean -y && systemctl daemon-reload
```

The script now does that itself, as the first step of a new install and of every `--optimize`, before any source build. That way any compiler, linker or library update from Ubuntu is already in place before nginx or PHP gets built against it. One function handles both cases; they only differ in what happens around the upgrade.

On Ubuntu 24.04 and later, a plain `apt upgrade` lets needrestart restart every service that uses an upgraded library. On a live web server that's nginx, PHP-FPM, Valkey and MariaDB, one after another, in whatever order it picks. I didn't want that, so the script suspends needrestart during the upgrade. The report then lists the services still on an old library, and says "Reboot needed" when the kernel or core libraries changed. You pick when to restart, with `--restart-all` or a reboot. A fresh install is different, since nothing is serving yet, so it restarts what needs it straight away, as before.

If dpkg fails partway through, the step repairs it once (`dpkg --configure -a`, then `apt-get -f install --no-remove`) and tries again. If it still fails, `--optimize` marks the step FAILED in its report, carries on tuning everything else, and exits non-zero. A local change to a package's config file is always kept (`--force-confold`), so the run never stops at a conffile prompt. `--optimize --dry-run` shows how many packages are due, and `SETUP_OPTIMIZE_APT=0` skips the upgrade for one run.

## A fresh install that failed on the mirror

I tested that release with a fresh install on my test server, and it failed halfway through. The hosting provider's Ubuntu mirror was answering 503 for `automake` and `libtool`, two packages the PHP build needs. Nothing was wrong with the script; the provider's copy of Ubuntu was down.

My first idea was to mirror Ubuntu's packages myself. That's a lot of storage to keep in sync, and it would just be one more mirror that can go down. apt already has the right tool for this, the [`mirror+file:` method](https://manpages.ubuntu.com/manpages/noble/man1/apt-transport-mirror.1.html). A sources entry points at a list of mirrors in priority order, and for each file that fails, apt moves on to the next mirror.

So the package step now starts by rewriting the Ubuntu entries in `ubuntu.sources` (or the older `sources.list`) to use two of these lists:

```text
# /etc/apt/setup-mirrors-archive.list
http://<the mirror this server already used>/ubuntu/   priority:1
http://archive.ubuntu.com/ubuntu/                       priority:2
http://mirrors.edge.kernel.org/ubuntu/                  priority:3
```

The security list works the same way and starts with the server's own security mirror. Since the mirror the server already used stays first, nothing changes on a normal day and the fast local mirror does the work. When it fails, apt falls back to Canonical's main archive, and then to kernel.org's copy.

This is safe because apt trusts the signatures, not the mirror. Every index is signed with Ubuntu's archive key, and apt checks that whichever mirror served the file. There are a few other guard rails:

- Only Ubuntu's own entries get rewritten. Third-party sources (MariaDB, Elasticsearch, Node.js) are left alone.
- If apt can't parse the rewrite, it's undone straight away. The script checks the result with `apt-cache policy` and puts the original files back if apt rejects it.
- `--purge basic` restores the original files byte for byte and removes the two lists.
- It's x86_64 only. ARM servers use `ports.ubuntu.com`, which has its own mirrors.

To prove it, I reran the failed test on the same server, with its own mirror still answering 503. The install finished, and the apt log showed `automake` and `libtool` coming from the fallback.

## Checking every live server before deleting code

The script still carried code for older releases. It accepted CPU fingerprints recorded by 1.22.0-1.22.4 builds, and it could restore `/etc/security/limits.conf` under one narrow condition. I wanted that gone, but deleting it blind is how a live server ends up with a surprise rebuild. So I first ran a read-only check across all 21 live servers:

- CPU fingerprints: all 50 `build.info` files (nginx, PHP, Valkey) record the current fingerprint and match their CPU exactly, so nothing needs the old acceptance.
- limits.conf: no server's file matches the template exactly, which is the only case where the restore would run, so it had never done anything.
- Memory: while I was at it, I checked for corrected memory errors (ECC). No server had logged a single one.

Both pieces came out, and that opened the way to a wider cleanup. One reviewer listed what looked unused, and a second one tried to prove each item was still needed. About 11,000 lines left the two repositories: dead variables, roughly 45 checks that could never fail, nginx templates the script never renders, old audit reports and finished benchmark tools. Nothing rebuilds and nothing behaves differently, and git history still has all of it.

## A 20-second walk through attachments

Every `--optimize` checks each site for SQLite use, so the PHP build only keeps the SQLite modules where something needs them. On a big XenForo forum, that check ran out of its 20-second budget every time. It was walking `data/` and `internal_data/`, where XenForo keeps every attachment, avatar and thumbnail. Those trees hold no code and no database, so a XenForo root now skips them (and `wp-content/uploads` for WordPress). On a test site with 603,001 files, the scan went from 2-2.8 seconds to 0.3, and it no longer grows with the attachments.

After that, 1.22.42 went out to all 21 live servers with `--optimize`. Every run succeeded, no service restarted, every page probe passed, and XenForo's error logs stayed empty.

The test server went back to its recorded clean state afterwards: the same 701 packages, twelve of them now at newer versions from Ubuntu's updates, which is the new upgrade step working as intended.
