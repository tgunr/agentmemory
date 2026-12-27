---
type: file_write
title: Wrote references/atomm-catalog.md documenting AtomM/xTool project catalog scraping
description: Skill web-scraping updated with Nuxt SSR payload and search API details for atomm.com
resource: agentmemory://observation/obs_mxkwapgy_90b88676e59f
tags: ["Nuxt 3 SSR payload / __NUXT_DATA__ devalue array decoding", "web scraping with pagination.total extraction", "Cloudflare 429 rate limiting and browser fetch workaround", "xTool/Autom API search endpoint without auth", "file_write"]
timestamp: 2026-12-12T20:56:38.002504+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 6
confidence: 1
---
# Summary

The agent used skill_manage to persist a new reference document for the web-scraping skill describing how to enumerate and size AtomM (xTool) project categories on atomm.com. The document captures the Nuxt SSR pagination decoding trick, the unauthenticated search API endpoint, machine codes, and Cloudflare rate-limit/workaround constraints. It is useful for sizing categories on a maker-product site and avoids fragile per-item page scraping.

## Facts
- File created: references/atomm-catalog.md, written via skill_manage as operation write_file with name web-scraping; success true, operations_applied 1.
- Project catalogs at https://www.atomm.com/laser-projects and https://www.atomm.com/print-projects; category pages use path /<catalog>/<category>/<subcategory> (e.g. /laser-projects/home-decor/wall-art).
- Machine filtering via ?machines=<code>; observed codes xTool P3 laser = ZY015 and UV Omni O1 = DT002. User's Eufy UV1 is not listed, so O1 counts are a usable proxy. Totals cap at 1000.
- Each catalog page embeds a Nuxt 3 devalue flat array in <script id="__NUXT_DATA__" type="application/json" data-nuxt-data="nuxt-app">; find object with pagination key, resolve index references with arr[v] to read total. Python snippet decodes this; example P3-filtered wall art = 345, unfiltered capped at 1000.
- Search API: POST https://xcs-api.xtool.com/community/v2/web/allpage/search with JSON body {"current":1,"pageSize":1,"type":"laser","types":["laser"],"machines":["ZY015"]}; returns data.pagination.total. type must match catalog (laser); type "print" returns error 10000 and print-side params are unverified; tags/tagIds accepted but do not filter; no working category parameter, so per-category counts need SSR category pages.
- Cloudflare behavior: rapid curl bursts yield 429 "Just a moment..." after about 25 requests; back off, fetch sequentially one file at a time, or use browser. With a Cloudflare-cleared browser session, fetch('/laser-projects/<slug>?machines=ZY015') from page context returns full HTML with SSR payload; keep batches to about 5 per JS call because Runtime.evaluate times out at ~5 s.
- grep -oE with long repetitions fails with "maximum repetition exceeds 255"; use Python re.finditer with manual max(0, m.start()-N) slices instead.
- Successful data flow: load laser-projects in browser and read machine codes from Machines dropdown, pull category tree from rendered nav or SSR payload, then fetch each category slug SSR page with and without ?machines= and extract pagination.total.
- Lint warning noted: body references 'references/tool-selection.md' but that file does not exist (dangling-reference warning).

## Concepts
- Nuxt 3 SSR payload / __NUXT_DATA__ devalue array decoding
- web scraping with pagination.total extraction
- Cloudflare 429 rate limiting and browser fetch workaround
- xTool/Autom API search endpoint without auth

## Files
- `references/atomm-catalog.md`

_Importance: 6 · Confidence: 1_
