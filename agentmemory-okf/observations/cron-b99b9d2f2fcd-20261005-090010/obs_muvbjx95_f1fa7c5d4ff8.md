---
type: CommandRun
title: eBay and Craigslist GPU price scrape returned zero results
description: Browser exec wrote empty market.json after both sites blocked or failed selector matching
resource: agentmemory://observation/obs_muvbjx95_f1fa7c5d4ff8
tags: ["web scraping", "browser automation", "eBay scraping", "Craigslist scraping", "anti-bot detection", "Pardon Our Interruption", "CSS selector mismatch", "GPU price tracking", "commandrun"]
timestamp: 2026-10-05T14:02:16.982121+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 4
confidence: 1
---
# Summary

The browser script attempted to harvest used GPU listings from eBay and Chicago Craigslist for four GPU models, but every query returned an empty items array. eBay pages either hit anti-bot interstitials ("Pardon Our Interruption", Error Page) or loaded result pages whose DOM no longer matched the li.s-item selector, and Craigslist pages loaded but returned no elements matching the static-result selectors. The scraped market.json is effectively empty, so the price-tracking pipeline needs updated selectors and/or bot-mitigation handling (cookies, delays, different site, or official APIs).

## Facts
- Script queried eBay (sort=_sop=15, LH_ItemCondition=3000 used-only) and chicago.craigslist.org (sort=date) for: rtx 3090 24gb, rtx 4080 super, tesla p40 24gb, rtx a4000
- eBay selectors used: li.s-item, .s-item__title, .s-item__price, a.s-item__link or a[href*="/itm/"]; retry logic sleeps 4s and reloads once if count == 0
- Craigslist selectors used: .cl-static-search-result, li.cl-static-search-result, .search-results li, a[href*="/d/"], .priceinfo; capped at 5 results
- All eBay searches returned list-item count n=0
- eBay titles indicate blocking: "🐴 Error Page | eBay" (ebay_3090) and "🐴 Pardon Our Interruption..." (ebay_p40)
- Other eBay titles loaded normally ("Rtx 4080 Super for sale | eBay", "Rtx A4000 for sale | eBay") but still contained 0 li.s-item elements
- All four Craigslist searches returned valid page titles (e.g., 'chicago for sale "rtx 3090" - craigslist') but empty items arrays
- Output written to $BH_AGENT_WORKSPACE/market.json; all entries empty or errored, no usable price data

## Concepts
- web scraping
- browser automation
- eBay scraping
- Craigslist scraping
- anti-bot detection
- Pardon Our Interruption
- CSS selector mismatch
- GPU price tracking
- market.json

## Files
- `market.json`

_Importance: 4 · Confidence: 1_
