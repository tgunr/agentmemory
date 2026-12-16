---
type: file_write
title: Scraping research notes for eBay and Craigslist
description: Documentation of browser selectors and anti-bot workarounds
resource: agentmemory://observation/obs_muvbn1t6_88d619aef8d7
tags: ["web scraping", "DOM selectors", "anti-bot bypass", "Akamai block", "asynchronous hydration", "file_write"]
timestamp: 2026-10-05T14:04:42.841860+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 6
confidence: 1
---
# Summary

The user documented verified browser selectors and anti-bot bypasses for eBay and Craigslist scraping. This information serves as a reference to fix the broken gpu_price_monitor.sh script, which is currently failing due to outdated markup assumptions.

## Facts
- eBay requires a warmup navigation to ebay.com to avoid Akamai bot blocks.
- eBay markup changed from li.s-item to li.s-card; selectors for title/price need updating.
- eBay search results hydrate asynchronously; requires a 3-second sleep after load.
- Craigslist results use div.cl-search-result with data-pid instead of li.cl-static-search-result.
- Craigslist selectors: title is a.posting-title, price is .priceinfo.
- Current gpu_price_monitor.sh script is broken due to stale regex/selectors.

## Concepts
- web scraping
- DOM selectors
- anti-bot bypass
- Akamai block
- asynchronous hydration

## Files
- `/Users/davec/.hermes/profiles/ollama/memories/gpu_price_monitor_browser_notes.md`

_Importance: 6 · Confidence: 1_
