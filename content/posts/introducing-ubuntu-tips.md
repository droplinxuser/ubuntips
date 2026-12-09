---
title: "Introducing Ubuntu Tips"
date: 2026-11-21T09:00:00+08:00
description: "A place to write down the things that took too long to figure out the first time."
tags: ["meta"]
---

Most of the notes on this site started as comments in a shell script.

Setting up an Ubuntu host isn't hard, but it's full of decisions that are easy to get slightly wrong. A PHP-FPM process manager can look fine at idle and fall over under load. A MariaDB buffer pool gets sized for a machine you no longer run. Some sysctl values only matter at 10,000 requests per second. Once I've worked one of these out, I want it written down somewhere, and this blog is where.

It's also an experiment in publishing. Everything here is Markdown in a git repository, rendered by Hugo and served as static files. There's no database, no admin panel and no plugin updates. The [next post](/posts/why-this-blog-is-a-static-site/) explains why I went that way.

## What I write about

The posts fall roughly into four groups:

- **Tuning notes.** Why a value is what it is, what it costs, and how to check that it actually applied. I don't trust a number that comes without a way to verify it.
- **Build and provisioning.** How the [setup script](https://github.com/droplinxuser/ubuntu-setup-script) that installs and tunes the whole stack is put together, including the parts that only exist so it can be run again safely.
- **Benchmarks, with the method.** A load test is easy to make look convincing. When a post has numbers, it also has the test bed, the order the setups ran in, and what I did to keep the runs fair.
- **Post-mortems.** Changes that looked safe in a dry run, packages that changed a default without saying so, and "optimisations" that turned out to be noise.

There will be the odd opinion, but the commands, the configuration and the measurements are what's useful.

## Where the numbers come from

The benchmarks here run on one dedicated host: a 6-core/12-thread Xeon with 62 GB of RAM on Ubuntu 26.04, with Angie, PHP-FPM, MariaDB and Valkey installed and tuned by the same script the posts describe. The content is generated, the load comes from [wrk](https://github.com/wg/wrk), and I rotate the run order so one setup doesn't always get the warm cache.

Every post with a results table follows two rules:

1. **Medians, not best runs.** I treat a single run as an anecdote. One early home-page result in the XenForo post was 30% off until the median of three rounds pulled it back in line.
2. **Say what the test can't show.** A benchmark that simulates a remote database with `tc netem` measures network latency and nothing else. It doesn't reproduce a remote server's CPU, disk or jitter, and the post should say so.

If something can't be measured on this hardware, the post says that instead of extrapolating.

## How the site gets built

The workflow is deliberately boring:

```bash
# write a post
hugo new content posts/some-topic.md

# preview
hugo server

# publish
git add -A && git commit -m "post: some topic" && git push
```

A push to `main` starts GitHub Actions, which builds the site and deploys it to GitHub Pages. Social cards, the sitemap and structured data come out of the same run. The build takes seconds, and what gets published is a directory of HTML, CSS and images.

So there's no runtime to patch either. There's no login to brute-force, no query string to inject into, and no upload directory to leave executable. For a blog about hardening servers, that seemed like the least I could do.

## What isn't here

- **Comments.** If you want to reply, email me or open an issue on the repository. I don't want to run a moderation queue.
- **A newsletter popup.** The [RSS feed](/index.xml) is how you subscribe.
- **Tracking scripts.** No analytics, no third-party fonts, no embeds that phone home.
- **Sponsored posts.** If that ever changes, the post will say so at the top.

## Corrections

If a command is wrong, a value is out of date, or a measurement doesn't reproduce, open a pull request or an issue on the repository. The posts are versioned in git, so every correction has a public history.

## Following along

The [RSS feed](/index.xml) gets you new posts without an algorithm choosing what you see. If you want the two ideas the rest of the site builds on, start with [why this blog is a static site](/posts/why-this-blog-is-a-static-site/) and [the one idempotent script](/posts/one-idempotent-script/).
