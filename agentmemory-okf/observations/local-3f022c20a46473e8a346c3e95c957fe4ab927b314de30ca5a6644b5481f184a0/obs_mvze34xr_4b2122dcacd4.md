---
type: WebFetch
title: eBay RTX 3090 search results scraping
description: browser_exec extracted item links from eBay search page
resource: agentmemory://observation/obs_mvze34xr_4b2122dcacd4
tags: ["web scraping", "browser automation", "eBay item links", "DOM querySelector", "webfetch"]
timestamp: 2026-11-02T15:03:59.677061+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 4
confidence: 1
---
# Summary

A browser automation script searched eBay for used RTX 3090 24GB graphics cards and extracted item URLs from search results. The script distinguished real product listings from eBay navigation placeholders, capturing listings including a GALAX RTX 3090 HOF Limited Edition and a Dell multi-GPU listing.

## Facts
- Navigated to eBay search URL for "rtx 3090 24gb" with condition filter LH_ItemCondition=3000 and sort _sop=15
- JavaScript extracted first 10 anchor links containing "/itm/" from the loaded page
- Identified real listing: GALAX GeForce RTX 3090 HOF Limited Edition 24GB (item 227593685065)
- Identified real listing: Dell NVIDIA GeForce RTX 3060 3070 3080 3090 8 10 12 24GB GDDR (item 198567281015)
- Output included placeholder navigation links (itm/123456) with empty or "Shop on eBay" text alongside real items
- Tool output was truncated after the third item entry

## Concepts
- web scraping
- browser automation
- eBay item links
- DOM querySelector

_Importance: 4 · Confidence: 1_
