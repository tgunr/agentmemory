---
type: Observation
title: eBay RTX 3090 scraping returned empty results
description: Browser automation searched eBay for RTX 3090 24GB listings
resource: agentmemory://observation/obs_mvmh0ffi_f5e6e0f4c20f
tags: ["eBay scraping", "browser automation", "JavaScript DOM querySelectorAll", "product listing extraction", "empty result", "observation"]
timestamp: 2026-10-24T14:04:51.867265+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 2
confidence: 1
---
# Summary

A browser automation script was run to scrape eBay listings for an RTX 3090 24GB. The JavaScript extracted up to eight matching item titles, prices, and links, but the DOM query produced no usable items. This suggests the eBay page markup or access conditions prevented extraction, so the listing data was empty.

## Facts
- Opened eBay search URL for rtx 3090 24gb with query parameters _sop=15 and LH_ItemCondition=3000: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- JavaScript selected .s-item elements, skipped index 0, and extracted title, price, and link using selectors .s-item__title, .s-item__price, and .s-item__link while excluding entries containing Shop on eBay or missing fields
- The script limited output to the first 8 items and returned an empty JSON list []
- Execution reported success true with exit_code 0; browser workspace was /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_5d0b0d2016174f69b133ea5bb6471943

## Concepts
- eBay scraping
- browser automation
- JavaScript DOM querySelectorAll
- product listing extraction
- empty result

_Importance: 2 · Confidence: 1_
