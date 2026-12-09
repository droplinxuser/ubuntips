---
title: "One error page, compiled into nginx"
date: 2026-12-02T01:20:00+08:00
description: "My setup script now builds nginx with its own small error page for 401, 403, 404 and 50x. It needs no configuration, still shows when PHP-FPM is down, and is sent in a way Cloudflare doesn't replace."
tags: ["nginx", "cloudflare", "performance", "xenforo", "wordpress"]
---

[My setup script](/posts/nginx-from-source-and-no-packages/) compiles nginx from source for every site it hosts: XenForo forums, WordPress blogs, Chevereto galleries and a few plain vhosts. Release 1.22.45 changes something every visitor sees sooner or later, the error page.

Until now, a missing file or a broken backend got nginx's built-in page, a bare `<h1>404 Not Found</h1>` in Times New Roman with no way back to the site. A few vhosts had their own `error_page` lines pointing at a page in the docroot, and some of those pages didn't exist any more.

## The page

![The 404 page in light mode: a large grey 404, "Page not found", one line of explanation, and two rounded buttons, Home and Try again](/img/posts/error-page-light.jpg)

![The same page in dark mode for a 502: "Bad gateway" with the same two buttons](/img/posts/error-page-dark.jpg)

It shows the status code, one line about that status, and two buttons. Home goes to `/` and Try again reloads the same URL. There's no site name, logo or domain, so it works for every site on the server. It uses the system font, follows the visitor's light or dark setting, fits a phone screen, and carries `noindex` so search engines don't keep the URL. No JavaScript, web font, image or second request: a bot hammering random URLs gets one small response and that's it. The page is about 1.3 KB.

## Why it's compiled in

The obvious approach is an `error_page` include in every vhost, plus an internal location serving a static file. I started there and dropped it. It needs a line in every vhost, including the ones operators wrote by hand, and it costs a file lookup and an internal redirect on every error. It also has awkward edge cases. An `auth_basic` or a vhost-wide `deny` blocks the error page too, and XenForo's guest cache uses an `error_page 418` hop that stops a second error page from firing.

The script already patches nginx's source before building. That's how it removes the `Server` header and the "nginx" line under every error page. nginx keeps its built-in pages as plain strings in one source file, so the same patch now swaps in the new page for 401, 403, 404, 500, 502, 503 and 504. That means:

- Every vhost, catch-all and location gets it with no configuration.
- It still works when everything else is broken. PHP-FPM down, a crashed backend or a missing config file doesn't matter, because the page lives inside the nginx binary.
- The real status code stays, with one deliberate exception (below).
- Application pages are left alone. A XenForo or WordPress 404 is rendered by PHP and passes through as before, and a vhost that sets its own `error_page` still wins.

Like the branding patch, this one checks the source before changing anything. If a future nginx release moves one of those strings, the script refuses that version and builds the last known-good one. After every build, it starts the new binary on a spare port and checks that a 404 and a 502 come back as exactly this page, byte for byte.

## The first version was 20 % slower

Every change to this script has to pass an A/B test with no loss beyond noise. The test server flooded both binaries with random URLs: 5 rounds, clock pinned at 3.6 GHz, arm order rotated each round.

The first version lost badly when the client asked for compression, 17-21 % fewer requests per second. I hadn't thought about that. nginx's own error page is about 150 bytes, and compressing 1.9 KB on every request costs far more. Both gzip and Brotli were doing that work for every 404 a bot triggered.

The fix was to compress the page once, at build time. Each page is now stored twice in the binary, plain and gzipped (about 730 bytes). When a client accepts gzip, nginx sends the stored bytes with `Content-Encoding: gzip`, deciding by nginx's own rules, the ones behind `gzip_http_version`, `gzip_proxied` and `gzip_disable`. Both compressors skip a response that already has an encoding, so no CPU goes into compressing error pages any more.

That left a smaller cost for clients that don't ask for compression: +2.3 % nginx CPU per request, just from sending more bytes. Trimming the page from 1.9 KB to 1.3 KB brought that within noise. Final numbers:

| Random-URL flood | req/s | p99 | nginx CPU per request |
|---|---|---|---|
| 404, client accepts gzip/Brotli | 143,179 -> 186,998 (+30.6 %) | 0.74 -> 0.38 ms | -42.6 % |
| 403, client accepts gzip/Brotli | 150,224 -> 185,938 (+23.8 %) | 0.64 -> 0.39 ms | |
| 404, no compression asked | 194,155 -> 190,071 (-2.1 %, within noise) | 0.38 -> 0.38 ms | +0.6 % (within noise) |

My servers sit behind Cloudflare, which always asks the origin for gzip, so real traffic takes the first row. A bot flood of 404s now costs the server less than it did with nginx's tiny default page.

## Getting past Cloudflare's own error page

Cloudflare handles origin errors two ways. It passes an origin's 500 and 503 through to the visitor, but replaces a 502 or 504 with its own branded "Bad gateway" page, unless you're on Enterprise with Origin Error Pages turned on. That would hide the new page exactly when it's needed most: PHP-FPM down, or a backend timing out.

So the compiled-in 502 and 504 pages go out with status 503. The title and text still say "Bad gateway" or "Gateway timeout", so the visitor still sees what went wrong. The access log records 503, while nginx's error log and `$upstream_status` keep the real cause. This only applies to nginx's own pages. An application that sends its own 502 with its own body passes through untouched.

Errors Cloudflare generates itself (520-527: origin unreachable, connection timed out) never reach the server. For those you need Cloudflare's Custom Errors.

## Old error_page lines

A vhost line like `error_page 404 /404.html;` would hide the new page, and one pointing at a missing file is worse. On the test server, a legacy `error_page 500 502 503 504 =503 /5xx.html;` pointed at a file that was gone, so when the backend went down, visitors got a 404.

Once the running nginx has the page, `--nginx` and `--optimize` comment out lines like that. A line only qualifies when it's purely cosmetic: every code is one of the seven, and the target is a static `.html`, `.png` or similar file. It becomes `# setup-error-page-off: error_page ...` and the report lists the file and line. Anything that routes is left in place: a named location like `error_page 404 = @backend`, a PHP fallback like `/index.php`, a redirect, `=200`, or other codes such as XenForo's 418 guest-cache hop. To keep your own page, uncomment the line and add `# keep`. The edited configuration has to pass `nginx -t`, or every file is put back. After `--optimize`, that test vhost answered a backend outage with 503 and the Bad gateway page.

## Checking nothing else changed

The patches only touch the path nginx uses for its own error pages. To be sure, I sent the same 20 requests to the old and new binaries and compared status, headers and body for each:

- 200 pages, plain, gzip and Brotli, over HTTP/1.0 and 1.1, with keep-alive;
- HEAD, 304 and 206 range requests;
- a large file, an image, a 301 redirect, a 405 and a 418;
- an upstream sending its own 502 and 404 bodies;
- a routed `error_page` fallback.

All 20 matched. The unit suites passed (3,926 and 118 checks), and the test server went back to its recorded clean state afterwards.

Updating is the usual `--optimize`. The build recipe changed, so every server rebuilds nginx once, and the same run tidies up the vhost lines.
