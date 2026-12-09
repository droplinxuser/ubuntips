---
title: "Getting --optimize down to one Valkey restart per run"
date: 2026-11-30T12:30:00+08:00
description: "An --optimize run could restart Valkey three times in a row. This release folds the configuration, build and BOLT restarts into one, with no change in throughput."
tags: ["valkey", "bolt", "xenforo", "systemd", "benchmark"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles Valkey from source and, on a host that can record branch samples, runs it through BOLT, which profiles a benchmark and lays out the hot code again. The goal this cycle was narrow: stop `--optimize` from restarting Valkey more than once.

## How it got to three restarts

An `--optimize` run handles Valkey in two steps. First the tuner rewrites `valkey.conf`. Some settings, such as the socket permissions, only apply at startup, so when one of those changes the tuner restarts the server. Then the build step brings the binary up to date. If upstream released a new Valkey, activating the new build is a second restart. If the build hasn't been through BOLT yet, it gets profiled and the optimized binary is swapped in, which is a third.

Each restart makes Valkey write its RDB snapshot and load it again. That keeps the cache and sessions across the restart, but on a busy forum with a large cache it's the slow part, and PHP can't reach its cache while it happens.

Fresh installs did the same thing in a different order. The server started, got restarted 20 seconds later for BOLT, and again five seconds after that when the installer wrote `valkey.conf`.

## BOLT never needed the live server

The BOLT profile doesn't come from the production server. Since 1.22.5 the tool boots a private, throwaway Valkey from the new build on its own socket, drives it with `valkey-benchmark`, and builds the optimized binary from that profile. The live server only ever needs the final binary.

So when a BOLT pass is due, the tuner and the build activation no longer restart anything. They write their changes, record that a restart is pending, and leave it to the BOLT swap, which restarts once and picks up the configuration, the new build and the optimized binary together. When BOLT can't swap (no branch samples on a VM, or too few samples), a new `restart` command does the single restart instead.

A fresh install now installs and BOLTs the build while the unit is still down, writes the configuration, and only then starts Valkey, once.

## Two problems the reviews found

Folding restarts together moves the risk around. I had two independent reviews try to break the change, and two of their findings mattered.

The first: a bad configuration would have been blamed on the binary. If the new `valkey.conf` failed to start, the folded restart would have fallen back from the BOLT binary to the plain build and then to the previous release, four or five failing restarts at about 30 seconds each, before the configuration came back. Now the configuration is restored first and the new binaries stay. The binary only falls back if the old configuration fails too.

The second: a deferred restart lived only in memory. An interrupted run would have left the new configuration written but never applied, and the next run would have seen nothing to do. The pending restart is now written to a file along with the process ID of the running server, so the next run applies it. If the server was rebooted or restarted by hand in between, the record is stale and is ignored rather than causing a needless restart.

## Measured restarts

This was one box: the Xeon E-2236 (6 cores, 12 threads, 62 GB, NVMe RAID0) on Ubuntu 26.04, with a XenForo 2.3.13 forum seeded with 20,000 members, 10,000 threads and 100,000 posts, sessions and the XenForo cache in Valkey, and search on Elasticsearch. While `--optimize` ran under `wrk` load, a probe pinged the Valkey socket every 20 ms and logged every outage, every process ID change and every systemd start.

| Pending at the run | Restarts, before | Restarts, after | Down, before | Down, after |
|---|---:|---:|---:|---:|
| Nothing | 0 | 0 | 0 | 0 |
| BOLT | 1 | 1 | 0.21 s | 0.24 s |
| BOLT + configuration | 2 | 1 | 0.46 s | 0.20 s |
| New build + BOLT + configuration | 3 | 1 | 0.70 s | 0.22 s |

No key was lost in any run. Each restart only costs about 0.2 seconds here because the test cache is small. On a production cache each restart also writes and reloads the whole snapshot, so the saving grows with the data.

The fresh install went from one start and two restarts to a single start. An `--optimize` straight after it changed no file and restarted nothing, so a new server and an optimized one end up in the same state.

## Throughput

The change only reorders work done during setup, so request speed shouldn't move, and the project's rule is that nothing may get slower. Five rounds per tier, clock pinned at 3.6 GHz:

| Tier (req/s, median) | 1.22.33 | 1.22.34 |
|---|---:|---:|
| Guest home, cached | 117,272 | 113,091-114,866 |
| Guest home, uncached | 361 | 361-362 |
| Guest thread, uncached | 382 | 381-383 |
| Member home | 323 | 323-324 |
| Member thread | 295 | 297 |

The first baseline of the day had been about 1.5 % faster on the uncached tiers than the new release. That's under my 3 % noise line, but the ranges didn't overlap, so I looked into it. I ran the old release's `--optimize` on the new state: it changed no file and no binary, and a run measured right afterwards matched the new release. The two releases build the same server. The box itself had drifted in between (view counters, a rebuilt cache), and the table above compares both on the same state.

One case still restarts twice: an `--optimize` with no BOLT pass to make, where the tuner needs a restart and a new release also changed the systemd unit. That's on the list for the next cycle.
