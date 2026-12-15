---
type: CommandRun
title: Web Scraping: eBay and Craigslist GPU Listings
description: Executing browser automation for GPU price extraction
resource: agentmemory://observation/obs_mw6j7srk_c98e5bbf6235
tags: ["web scraping", "browser automation", "DOM manipulation", "data extraction", "GPU market pricing", "commandrun"]
timestamp: 2026-11-07T15:01:58.491136+00:00
source: agentmemory
session_id: local-699766b474e825d212b35b92e4b9779c43ce00d9014f5ff0b7c2efc7fd6051ea
importance: 4
confidence: 1
---
# Summary

The agent ran a custom Python script via browser_exec to scrape specific GPU hardware listings from eBay and Craigslist. This was done to bypass previous issues with asynchronous JavaScript execution during data extraction. The results provide a snapshot of current market availability and pricing for the requested GPUs.

## Facts
- Extracted eBay listings for RTX 3090 24GB, RTX 4080 Super, Tesla P40, and RTX A4000.
- Extracted Craigslist listings for Tesla P40 and RTX A4000 in Chicago.
- eBay RTX 3090 listings found with prices ranging from $563.73 to $1,199.00.
- eBay RTX 4080 Super listings returned several components (heatsinks, PCBs) and two actual cards ($1,111.11 and $1,199.00).
- Tesla P40 and RTX A4000 searches returned zero results for both eBay and Craigslist.

## Concepts
- web scraping
- browser automation
- DOM manipulation
- data extraction
- GPU market pricing

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_a835d50e77d245d9aa8f129c13958e1c`

_Importance: 4 · Confidence: 1_
