---
type: CommandRun
title: eBay RTX 3090 scraping returned empty results
description: Browser automation script parsed eBay search HTML but found no items
resource: agentmemory://observation/obs_mvze2q4x_16aa52c2afa7
tags: ["web scraping", "regex HTML parsing", "browser automation", "eBay", "commandrun"]
timestamp: 2026-11-02T15:03:40.491758+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 3
confidence: 1
---
# Summary

A browser automation script attempted to scrape eBay search results for RTX 3090 24GB graphics cards. Despite successful execution, the regex-based HTML parser returned an empty list, suggesting the page structure did not match expected patterns or content was dynamically loaded.

## Facts
- Script navigated to https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- Used regex to extract s-item__wrapper elements containing title, price, and link
- Output was empty array "[]", indicating no items were successfully parsed
- Command completed with exit_code 0 and success true
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae

## Concepts
- web scraping
- regex HTML parsing
- browser automation
- eBay

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 3 · Confidence: 1_
