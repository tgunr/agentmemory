---
type: FileRead
title: GPU Price Monitor Browser Scraping Notes
description: Reference guide for eBay and Craigslist browser-based scraping
resource: agentmemory://observation/obs_mxnlr0e0_7115f27dc338
tags: ["browser automation", "web scraping", "DOM traversal", "anti-bot bypass", "async hydration", "iframe navigation", "fileread"]
timestamp: 2026-12-14T18:24:41.400733+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 6
confidence: 1
---
# Summary

The file contains verified browser-tool selectors and workarounds for scraping eBay and Craigslist. It provides specific strategies for handling anti-bot measures, async content hydration, and iframe-based descriptions.

## Facts
- eBay scraping requires a "warm-up" navigation to ebay.com to avoid Akamai/bot blocks.
- eBay results use `li.s-card` markup; `li.s-item` is obsolete.
- eBay prices must be extracted via regex from `innerText` because specific price classes are missing.
- eBay item descriptions are hosted in a separate iframe at `itm.ebaydesc.com/itmdesc/<itemid>`.
- Craigslist scraping requires traversing ancestors from `a[href*="/view/d/"]` links to find price text.
- Craigslist results for certain GPUs (P40, A4000) in Chicago are currently dominated by "WE BUY" ads.

## Concepts
- browser automation
- web scraping
- DOM traversal
- anti-bot bypass
- async hydration
- iframe navigation

## Files
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/memories/gpu_price_monitor_browser_notes.md`

_Importance: 6 · Confidence: 1_
