---
title: "Should Centrifugo be compiled from source too?"
date: 2026-12-02T20:10:00+08:00
description: "I built Centrifugo from source, once like the release and once for AVX2-class CPUs, and compared both with the release binary. Nothing moved beyond noise at 4,000 or 10,000 sockets, so the verified release binary stays."
tags: ["performance", "benchmark", "compiler", "pgo", "security"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles nearly everything it serves with. nginx, PHP and Valkey are built from source with `-march=native`, LTO and BOLT. When I added [Centrifugo](/posts/centrifugo-at-forum-scale/) I made it the exception: the script installs the upstream release binary and verifies it, but doesn't compile it.

The obvious question came right back. If compiling pays off for everything else, why not for Centrifugo? So I ran the A/B.

## Go's options

Centrifugo is a static Go binary, so my C toolchain recipe doesn't apply. Go has two things of its own to try:

- `GOAMD64` levels. The release is built for `v1`, the baseline every x86-64 CPU runs. `v3` lets the compiler assume AVX2-class instructions, which is as close as Go gets to `-march=native`.
- Go PGO. The compiler can take a CPU profile from a real workload and optimize the hot paths, roughly what PGO does for PHP.

`v3` is the cheap one to test, so I started there.

## How I built the arms

I wanted to change only the compiler target, so the source builds had to match the release as closely as I could get them:

- Same source: Centrifugo v6.10.4 from GitHub's archive of the tag. The archive is accepted only if its tree equals `git archive` of the same tag from a clone whose tag commit matches the remote. An archive isn't byte-stable over time, but its tree is.
- Same Go: the version the tag's own release workflow builds with, Go 1.27.4, downloaded from go.dev and accepted only if it matches the SHA-256 go.dev publishes for it.
- Same flags: the upstream ldflags, CGO off, `-trimpath`.
- Two arms. `src-v1` uses `GOAMD64=v1` like the release, and `src-v3` uses `GOAMD64=v3`. Having `src-v1` in the run means any gap between the release and `src-v3` can be split into "my build" and "v3".

The release isn't reproducible bit for bit (it embeds its own build time and other values), so `src-v1` is the closest control there is.

The toolchain and the arms lived outside anything that serves, and a systemd drop-in switched the live unit between binaries. Configuration, hardening and the load ladder were the same as in [the load test that set the defaults](/posts/centrifugo-at-forum-scale/), on the Xeon E-2236 test host, with the load generator on the same host. I used the in-process memory engine, which [tied Valkey at 4,000 sockets and did better at 10,000](/posts/centrifugo-memory-or-valkey-engine/) earlier the same day.

## Numbers

| Arm | 4,000 sockets p50 / p99 | 10,000 sockets p50 / p99 | Centrifugo CPU at 10,000 |
|---|---|---|---|
| release | 2.5 / 4.7 ms (round 2; round 1 p99 14.9 ms) | 37 / 46-50 ms | 0.73-0.74 cores |
| src-v1 | 2.5 / 4.7 ms | 35-36 / 45-46 ms | 0.73 cores |
| src-v3 | 2.5 / 4.7 ms | 37 / 46 ms | 0.73 cores |

At 4,000 sockets the three arms are identical. The release's 14.9 ms p99 in round 1 is a single outlier; the same binary did 4.7 ms in round 2, like the others.

At 10,000 sockets `src-v1` has a median 1-2 ms lower. But that arm is built like the release, so it's a control and not something that could change what I ship. Its own p50 moved by 1 ms between rounds, and the release's p99 by 4 ms. `src-v3`, the arm that should have gained the most, lands right on the release's numbers. CPU is 0.73 cores for every arm, within 0.01 of the release.

None of these gaps is beyond run-to-run noise. My rule for a new default is [at least 2 % faster somewhere and slower nowhere](/posts/setup-script-1-22-5-before-and-after/), and `src-v3`, the only real candidate, shows no gain at all over the release.

A third round also ran, and every arm in it was worse, with more CPU and higher latency for the release and both source builds alike. When all arms move together like that, it's the host that was disturbed, not the binaries, so I left that round out rather than average it in.

## Keeping the release binary

Building from source would cost something on every server. The script would need a Go toolchain to download, verify and keep current next to the clang it already maintains, just to build one service. Fetching modules and compiling at install time is one more step that can break during an `--optimize` run. And I'd lose upstream's verification: the release binary is checked against `checksums.txt`, GitHub's own digest and, where cosign is installed, the Sigstore bundle. A local build can only be checked against itself.

With no measured gain, that's an easy call. `setup.sh --centrifugo` keeps installing the verified release binary, and no Go toolchain goes on servers.

## Go PGO, and other things I didn't measure

The build script can also make a PGO arm, from a CPU profile taken on a separate loopback instance under the same kind of load. I didn't build or run it, so I have no number for it. I skipped it because of the `v3` result: letting the compiler use AVX2 everywhere changed nothing, which suggests Centrifugo at this load isn't limited by how tightly its Go code is compiled. PGO could still behave differently. I just haven't spent the time on it, so it's untested rather than rejected.

Other gaps in this test:

- AMD. Everything ran on the Xeon, nothing on the AMD EPYC 7401P (Zen 1) server.
- More rounds. Two clean rounds per arm show that nothing large is there, but they can't resolve a difference of a few percent.
- A separate load generator host. It shared the CPUs with Centrifugo, as in the earlier tests, which inflates the 10,000-socket numbers for every arm.
- Loads beyond 10,000 sockets. That covers my largest boards at peak, but a much bigger load could show a difference these runs can't.
