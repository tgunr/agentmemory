---
type: Error
title: eBay RTX 3090 search returned internal error page
description: Browser automation attempted to retrieve eBay listings for an RTX 3090 24GB query
resource: agentmemory://observation/obs_mvmh0osw_6edc4bed2e10
tags: ["eBay search", "browser automation", "RTX 3090", "web page error", "product listing retrieval", "error"]
timestamp: 2026-10-24T14:05:04.011690+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 2
confidence: 1
---
# Summary

A browser automation script opened an eBay search results page for an RTX 3090 24GB and waited for load. Instead of listings, eBay displayed an internal error page. This prevents pricing or inventory research for that query until a working retrieval path is found.

## Facts
- browser_exec opened https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000 and waited for page load.
- The page body text began with “SORRY” and “Something went wrong on our end”, with reference code 0.26c84d17.1792850703.1293593.
- The tool reported success: true and exit_code 0, but no eBay search results or product data were extracted.
- Browser workspace was /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_5d0b0d2016174f69b133ea5bb6471943.

## Concepts
- eBay search
- browser automation
- RTX 3090
- web page error
- product listing retrieval

_Importance: 2 · Confidence: 1_
