---
title: "Trimming XenForo's HTML on the server"
date: 2026-12-19T03:20:00+08:00
description: "Removing the indentation and line breaks of XenForo's templates makes pages 9 to 14% smaller, and 8 to 10% smaller after gzip, for 0.3 to 2.2 ms of PHP per page. Measured for guests and members, with and without the add-on that does it."
tags: ["xenforo", "php", "benchmark"]
---

XenForo's templates are indented with tabs and spread over many lines, and that layout goes out with every page. On a thread page about one byte in eight is indentation or a line break that the browser never shows. Compression shrinks it, but not to nothing, and every uncached page view pays for it again: PHP builds the bytes, a page cache stores them, the network carries them and the browser parses them.

[USS Accelerator](https://github.com/droplinxuser/xenforo-uss-accelerator) 1.13 now trims every public page before it is sent, for guests and members, much like Tengine's [trim filter](https://tengine.taobao.org/document/http_trim_filter.html) does in front of the web server. The result: pages 9 to 14% smaller, 8 to 10% smaller after gzip, for 0.3 to 2.2 ms of PHP per page.

## What the trim changes

It removes only whitespace the browser would collapse anyway, so a trimmed page looks exactly like the original.

- A run of spaces, tabs and line breaks that holds a line break becomes one line break.
- Line breaks and tabs between the attributes of a tag become one space.
- HTML comments go, except conditional comments and the add-on's own two page markers (see the update below).
- Pages the add-on loads within the site (its in-site navigation) are trimmed the same way.

What it never touches:

- the contents of `script`, `style`, `textarea`, `pre` and `code`, so posted code keeps its spacing;
- elements whose class or inline style keeps whitespace: XenForo's `u-preWrap`, its diff view, CodeMirror, anything with `white-space: pre`;
- attribute values;
- spaces within a line. Collapsing them saved 1 byte on a 260 KB page and took 0.7 ms.

It matches only ASCII whitespace, so it can never cut a multi-byte UTF-8 character in half. On every page in the benchmark, the trimmed and untrimmed versions have the same elements, the same visible text and the same `pre` and `code` content.

## How I measured

Each page was requested 40 times in each of three setups, as a guest and as a logged-in member, from the server itself so the network added no delay:

| Setup | What runs |
|---|---|
| XenForo | XenForo 2.3.14, add-on disabled |
| add-on | USS Accelerator 1.13.0 with the trim switched off in `config.php` |
| + trim | USS Accelerator 1.13.0 as shipped |

- Pages: the forum list (home), a forum, a 20-post thread page, a member profile and latest activity.
- Every request carried a unique query string, so PHP built every page: no page cache.
- Time is the median time to first byte. Size is the body as sent, and the same body through `gzip -6`.
- PHP 8.6 FPM with OPcache, MariaDB, Valkey as XenForo's cache. The PHP pool was reloaded after each change of setup.

One trap on the way: this pool didn't notice the edited `config.php` until it was reloaded, so my first "trim off" run quietly measured the trim again. Reload PHP-FPM after a config change before you trust a comparison.

The test board holds little data, so real forum pages are bigger. The savings should grow with them, since the whitespace comes from the templates around every post, thread and member.

## Guests

| Page | KB: XenForo | add-on | + trim | saved | gzip KB: XenForo | add-on | + trim | saved | ms: XenForo | add-on | + trim |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| home | 46.6 | 47.1 | 40.9 | 13.2% | 10.0 | 10.1 | 9.0 | 10.5% | 18.9 | 19.4 | 19.3 |
| forum | 88.3 | 88.7 | 79.4 | 10.5% | 10.5 | 10.6 | 9.6 | 9.9% | 19.4 | 20.4 | 20.7 |
| thread | 136.6 | 137.1 | 117.9 | 14.0% | 13.3 | 13.4 | 12.2 | 9.3% | 28.5 | 27.9 | 29.4 |
| profile | 31.3 | 31.7 | 28.2 | 11.3% | 8.3 | 8.4 | 7.6 | 10.0% | 12.5 | 12.9 | 14.4 |
| latest activity | 43.7 | 44.1 | 40.2 | 8.9% | 8.5 | 8.6 | 7.8 | 9.1% | 16.9 | 17.8 | 17.5 |
| **all five** | **346.5** | **348.7** | **306.6** | **12.1%** | **50.6** | **51.1** | **46.2** | **9.8%** | **96.2** | **98.4** | **101.2** |

Without the trim the add-on adds less than 0.5 KB to a guest page. With it, every guest page is smaller than plain XenForo's.

## Members

| Page | KB: XenForo | add-on | + trim | saved | gzip KB: XenForo | add-on | + trim | saved | ms: XenForo | add-on | + trim |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| home | 70.3 | 125.0 | 115.2 | 7.8% | 12.9 | 21.1 | 19.5 | 7.6% | 19.0 | 27.0 | 29.3 |
| forum | 130.8 | 132.3 | 117.1 | 11.5% | 14.8 | 15.6 | 14.1 | 9.8% | 24.2 | 25.4 | 26.1 |
| thread | 262.1 | 264.8 | 232.6 | 12.1% | 24.3 | 25.4 | 23.2 | 8.8% | 38.1 | 39.4 | 39.7 |
| profile | 69.6 | 70.7 | 64.0 | 9.4% | 14.7 | 15.2 | 14.0 | 8.3% | 15.2 | 15.5 | 15.6 |
| latest activity | 65.2 | 66.3 | 60.5 | 8.7% | 11.2 | 11.7 | 10.8 | 8.1% | 18.2 | 18.9 | 19.4 |
| **all five** | **598.0** | **659.1** | **589.4** | **10.6%** | **78.0** | **89.1** | **81.6** | **8.5%** | **114.8** | **126.1** | **130.2** |

The member home page is the exception. It carries the add-on's shoutbox widget, with its newest 20 shouts and the live-update setup, which is 55 KB more than XenForo alone. The full shoutbox page went from 146.0 KB to 138.9 KB with the trim (4.8%), 18.9 KB to 17.6 KB after gzip; its shout rows were already written without indentation.

## What it costs

Trimming saved copies of the pages 50 times each:

| Page (member) | before | after | trim time |
|---|---:|---:|---:|
| thread | 264.8 KB | 232.6 KB | 2.17 ms |
| forum | 132.3 KB | 117.1 KB | 0.98 ms |
| shoutbox | 146.0 KB | 138.9 KB | 0.94 ms |
| home | 125.0 KB | 115.2 KB | 0.90 ms |
| profile | 70.7 KB | 64.0 KB | 0.50 ms |
| latest activity | 66.3 KB | 60.5 KB | 0.49 ms |

No database query is added. In the end-to-end medians above, the difference stays within the run-to-run noise of 1 to 2 ms.

My first version walked the page tag by tag in PHP and needed 5.5 ms for the thread page. The shipped one makes three passes with PCRE, which PHP compiles to machine code: comments, tags split over several lines, and line breaks. Each pass steps over `script`, `pre` and the other blocks it must not touch with `(*SKIP)(*FAIL)`. A page with an element that keeps whitespace through its class or style still takes the slow, careful path, because only that one follows the element's nesting.

## Worth it?

About 10% fewer bytes on the wire and 10 to 14% less in a page cache, for 1 to 2% more PHP time on an uncached page. nginx's FastCGI cache stores pages uncompressed, so the same cache holds that many more pages.

It is on whenever the add-on is enabled. To switch it off, for example when another add-on depends on its own spacing, add one line to `src/config.php`:

```php
$config['ussAccelerator']['htmlTrim'] = false;
```

## Update: 1.13.1

1.13.0 removed one kind of comment it should have kept. The add-on wraps each page's content in two comments, `<!--ussAcc:frame-->` and `<!--/ussAcc:frame-->`, and its in-site navigation reads them to know which part of the page to swap when you follow a link. With the markers gone, navigation fell back to a rougher guess of that area. Pages still worked, which is why the benchmark checks above didn't catch it: they compared what the browser shows, not what the add-on's own script looks for.

I found it while checking the trim against three live forums, as a guest and as a member, before installing it there. Every page rendered the same trimmed and untrimmed, at desktop and phone width, but the list of removed comments showed the two markers. [1.13.1](https://github.com/droplinxuser/xenforo-uss-accelerator/releases/tag/v1.13.1) keeps them; all other comments still go. The sizes and times above are unchanged: the two markers are 39 bytes.

Those live checks also showed something about the savings. Guest pages on the live forums got 9 to 13% smaller, in line with the test board. Member pages there didn't shrink at all, because the style their members use was already written without indentation or comments. If your style is like that, the trim costs a pass over the page and saves nothing, and you can switch it off with the line above.
