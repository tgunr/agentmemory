---
type: CommandRun
title: eBay RTX 3090 price scraping via browser automation
description: browser_exec ran Python to scrape eBay search results for GPU prices
resource: agentmemory://observation/obs_mvze2vr1_d2e81c3f307c
tags: ["web scraping", "browser automation", "eBay price extraction", "reguläre Ausdrücke", "regular expressions", "commandrun"]
timestamp: 2026-11-02T15:03:47.771114+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 4
confidence: 1
---
# Summary

A browser_exec tool ran Python code to open an eBay search results page for RTX 3090 24GB GPUs in used condition, extract the page's inner text, and use regex to find dollar prices. The output showed multiple price matches around $1,340–$1,480, along with lower values that may be shipping or accessory listings. This matters as market price data collection for GPU listings.

## Facts
- URL: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- Extracted prices included $1,340.00, $1,480.00, $20.00, $520.00, $21.19, $563.73, $807.48
- Workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae
- Command exited with code 0 and succeeded

## Concepts
- web scraping
- browser automation
- eBay price extraction
- reguläre Ausdrücke
- regular expressions

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 4 · Confidence: 1_
