---
type: CommandRun
title: Craigslist GPU search scraping completed
description: browser_exec scraped chicago.craigslist.org for four GPU queries
resource: agentmemory://observation/obs_mvwh1ozc_0a8fbd4b3385
tags: ["web scraping", "browser automation", "Craigslist search", "GPU market research", "commandrun"]
timestamp: 2026-10-31T14:03:32.662383+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 4
confidence: 1
---
# Summary

A browser automation script scraped Craigslist search result pages for four GPU-related queries using JavaScript DOM queries. It extracted item titles, prices, and listing links, returning results for RTX 3090, RTX 4080, and RTX A4000 while Tesla P40 yielded no matches. The data provides a snapshot of used GPU pricing and availability in the Chicago area.

## Facts
- Queries executed: rtx 3090, rtx 4080, tesla p40, rtx a4000
- rtx 3090: 5 results, prices $550-$2,500 (Logan Square, south chicagoland)
- rtx 4080: 4 results, prices $299-$1,875 (Logan Square, Waukesha, Dayton)
- tesla p40: 0 results returned
- rtx a4000: 2 results, $800-$900 (Grand Rapids)
- Extracted fields per item: title, price, Craigslist view link
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d

## Concepts
- web scraping
- browser automation
- Craigslist search
- GPU market research

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d`

_Importance: 4 · Confidence: 1_
