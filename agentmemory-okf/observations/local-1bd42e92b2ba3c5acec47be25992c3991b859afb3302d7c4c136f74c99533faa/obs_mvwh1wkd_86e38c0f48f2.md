---
type: Observation
title: eBay RTX 3090 search blocked by bot protection
description: Browser automation attempt to scrape eBay listings for RTX 3090 24GB returned an interruption page and zero results
resource: agentmemory://observation/obs_mvwh1wkd_86e38c0f48f2
tags: ["eBay scraping", "browser automation", "bot detection / CAPTCHA interstitial", "DOM selectors", "product listing extraction", "observation"]
timestamp: 2026-10-31T14:03:42.491436+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 2
confidence: 1
---
# Summary

An attempt was made to collect RTX 3090 24GB listings from eBay using browser automation and custom JavaScript selectors. eBay's bot protection served an interruption page instead of results, so no product data was extracted. This suggests scraping eBay directly is unreliable and alternative approaches (different endpoints, APIs, or manual/other sources) are needed.

## Facts
- Navigated to eBay search URL for "rtx 3090 24gb" with condition filter 3000 and sort parameter _sop=15
- Page displayed "🐴 Pardon Our Interruption..." indicating eBay bot detection / interstitial challenge
- DOM queries against .s-item__wrapper, .s-item, and li.s-item selectors found no usable listings; results array was empty []
- Selector logic filtered titles containing "RTX" and excluded "Shop on" prefix, but matched nothing
- Tool reported success:true with exit_code 0 despite returning no data, so failure was silent at the tool level
- Browser workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d

## Concepts
- eBay scraping
- browser automation
- bot detection / CAPTCHA interstitial
- DOM selectors
- product listing extraction

_Importance: 2 · Confidence: 1_
