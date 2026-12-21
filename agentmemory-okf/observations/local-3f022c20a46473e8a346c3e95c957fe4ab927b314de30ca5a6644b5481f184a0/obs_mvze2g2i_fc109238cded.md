---
type: CommandRun
title: eBay RTX 3090 search found 4 items
description: Browser automation scraped eBay search results page
resource: agentmemory://observation/obs_mvze2g2i_fc109238cded
tags: ["web scraping", "eBay search", "browser automation", "s-item", "commandrun"]
timestamp: 2026-11-02T15:03:27.446231+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 3
confidence: 1
---
# Summary

Browser automation navigated to an eBay search results page for RTX 3090 24GB with a used condition filter, waited for load, and extracted the full HTML. The page contained 4 s-item elements indicating product listings were present, and the response included standard eBay metadata tags. The canonical URL differed slightly from the requested sort parameter.

## Facts
- Navigated to https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- Page loaded successfully and HTML was retrieved via JavaScript execution
- Found 4 occurrences of 's-item' class in the page HTML
- Canonical URL in HTML shows _sop=12 instead of requested _sop=15
- HTML snippet includes eBay meta tags for description, og:image, og:site_name

## Concepts
- web scraping
- eBay search
- browser automation
- s-item

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 3 · Confidence: 1_
