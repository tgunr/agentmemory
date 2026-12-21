---
type: CommandRun
title: eBay GPU listing search returned no results
description: browser_exec scraped 4 GPU queries, all empty
resource: agentmemory://observation/obs_mvze2adf_5241d285692e
tags: ["web scraping", "eBay scraping", "regex HTML parsing", "browser automation", "commandrun"]
timestamp: 2026-11-02T15:03:20.062624+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 3
confidence: 1
---
# Summary

A browser_exec script attempted to scrape eBay used/listing pages for four GPU models using regex on document outerHTML. All queries returned empty arrays, indicating either no matching results, anti-scraping blocks, or regex parsing failures. The code extracted titles, prices, and links from s-item elements but found none across all four searches.

## Facts
- Searched eBay for 4 GPU models: rtx 3090 24gb, rtx 4080 super, tesla p40 24gb, rtx a4000
- All 4 queries returned empty results arrays (no listings found)
- Used condition filter LH_ItemCondition=3000 (used) and sort _sop=15
- Parsed eBay search HTML via regex for s-item__title, s-item__price, s-item__link
- Workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae
- Exit code 0, success true, no exceptions raised

## Concepts
- web scraping
- eBay scraping
- regex HTML parsing
- browser automation

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 3 · Confidence: 1_
