---
title: "Why this blog is a static site"
date: 2026-11-20T18:30:00+08:00
description: "No database, no admin panel, nothing to patch. What I gave up for that, and when I'd pick a CMS instead."
tags: ["hugo", "static-site", "security"]
---

A blog about hardening servers shouldn't be the softest target on its own stack, so the obvious choice of a CMS was out from the start.

## What I needed

- Markdown posts with syntax highlighting and tables
- pages that load fast on a phone over a mediocre connection
- nothing that needs a security patch on a Tuesday night
- running costs of roughly nothing
- every post in git, so a local agent or a shell script can edit it as easily as I can

The last one matters more than it looks. If the source of truth is a database, every change goes through an API, an admin session or a migration. If it's a directory of text files, an editor, a script and a coding agent all work the same way.

## What a conventional blog engine brings with it

A typical CMS stack is a language runtime, a database, a web admin, plugins and a theme. Each one can be exploited, and each has its own release schedule:

| Component | Typical failure mode |
|---|---|
| Runtime (PHP, Node) | RCE in a dependency reachable from a request path |
| Database | Credential leak, SQL injection, unpatched service exposed on a socket |
| Admin panel | Brute force, stolen session, vulnerable plugin endpoint |
| Upload directory | A file that ends in `.php` and gets executed |
| Plugins and themes | Abandoned code, supply-chain compromise |
| Search add-on | Index corruption, another service to keep running |

None of this is hypothetical. It's the normal background noise of running WordPress, and the answer to it is a patch routine, a WAF and monitoring. For a blog that changes a few times a month, that's a lot of machinery to protect some text.

## What's left with a static site

The published site is a directory of files, and a request is a file read. This site has:

- no database and no database credentials
- no login form, session cookie or password reset flow
- no upload endpoint and no writable web root
- no server-side includes and no template evaluated per request
- no third-party JavaScript, fonts or analytics

What's exposed is the CDN serving the files, plus whatever is in this repository. A compromised post can change text, but there's no database behind it to get into.

## The pipeline

The input is `hugo.toml` (site config, menus, output formats) plus `content/posts/*.md`. A push to `main` runs `.github/workflows/pages.yml`:

1. install the pinned Hugo version,
2. build once to produce `public/index.json`,
3. render a 1200×630 social card per post with headless Chrome,
4. build the final site (minified, fingerprinted assets),
5. upload the artifact and deploy it to GitHub Pages.

The build takes a few seconds, and the same commands work locally:

```bash
hugo new content posts/some-topic.md   # from the archetype
hugo server                            # http://localhost:1313
hugo --minify --gc                     # what CI runs
```

Since the output is static, rolling back is easy: revert the commit, push, and the previous version is live again in under a minute. There's no migration, and no cache to flush beyond the CDN's own.

## Search without a server

Dropping the database also drops the search backend, which is usually where the "you can't do that statically" arguments start. Hugo can emit every post as JSON:

```json
{ "title": "...", "url": "/posts/...", "date": "...", "tags": [...], "markdown": "..." }
```

The browser only fetches that file when the search box gets focus, then filters it locally. It's a few kilobytes per post and a `String.includes`, not a real full-text index, but at this blog's size it returns results instantly and costs nothing to run. At a few thousand posts I'd move to a prebuilt index such as Pagefind, and the rest of the pipeline would stay the same.

## What I gave up

| Static site | Conventional CMS |
|---|---|
| No in-browser editor by default | Rich admin UI |
| Rebuild required for every change | Instant publish |
| Comments need a third party | Built in |
| Nothing to patch | Patch treadmill |
| Search is client-side | Search server included |
| Preview is local or a branch deploy | Preview is built in |

Most of those have a workaround: a git-based CMS for editing in the browser, a hosted comment service, Pagefind for search. What you can't get back is the simplicity of a CMS where writing a post is one form submission.

## Caching, and where GitHub Pages stops

Assets are minified and fingerprinted (`style.min.<hash>.css`), so every deploy produces new URLs and no browser can serve stale CSS. The build takes care of that.

It doesn't take care of response headers. GitHub Pages sends `cache-control: max-age=600` for everything and ignores `_headers` files. The repository still has a `static/_headers` with the policy I want (HTML revalidated, hashed assets immutable, images cached for a week), because it works unchanged on Cloudflare Pages. To get that policy in front of GitHub Pages you'd proxy the DNS records through Cloudflare and add cache rules; the [README](https://github.com/droplinxuser/ubuntips) covers both setups.

In practice that costs ten minutes of cache lifetime on HTML. Because asset names are fingerprinted, the worst case is a slightly stale homepage, never a broken stylesheet.

## When I'd pick a CMS instead

A static site is a bad fit if any of these apply:

- **Non-technical authors.** If nobody on the team wants to touch git, use a CMS.
- **Frequent, tiny edits.** Rebuilding and pushing for a typo fix is fine. Doing it fifty times a day isn't.
- **Per-user content.** Comments, memberships, dashboards and personalisation need a runtime.
- **Search over a large corpus.** Client-side filtering stops scaling, and you need an index service.
- **A publication with an editorial workflow.** Draft review, scheduled publishing and roles are things a CMS already does.

## Running costs

GitHub Pages serves the site and the certificate for free. The repository holds the source and Actions builds it. There's no VPS, no database volume and no backup job; the backup is `git clone`.

Not much can go wrong either. A bad build fails before it deploys, a bad deploy is reverted with one commit, and if the host disappeared tomorrow I could rebuild the whole site from the repository in minutes. Publishing has a little more friction than a CMS, and in return there's almost nothing to operate. For a blog that's read far more often than it's written, I'm happy with that.
