---
type: CommandRun
title: Craigslist RTX 3090 search returns empty results
description: browser_exec scraped chicago.craigslist.org for rtx 3090 listings, got []
resource: agentmemory://observation/obs_mvwh0esw_4735c1e8f814
tags: ["web scraping", "browser automation", "DOM selectors", "Craigslist search scraping", "GPU price monitoring", "empty results debugging", "commandrun"]
timestamp: 2026-10-31T14:02:32.813092+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 3
confidence: 1
---
# Summary

The agent attempted a Craigslist search for RTX 3090 listings in Chicago using browser_exec with JS DOM scraping of legacy Craigslist selectors. The script executed cleanly but returned zero results, indicating either the selectors no longer match Craigslist's current markup, the results rendered client-side after the JS ran, or the page served an anti-bot/empty response. This matters because the scraping selectors need updating (e.g., to the newer search-result card structure or awaiting dynamic content) before price-monitoring can work.

## Facts
- Navigated to https://chicago.craigslist.org/search/sss?query=rtx+3090&sort=date
- Selector query used: '.cl-static-search-result, .result-row' for result containers
- Extracted fields attempted: title (.result-title, .title, fallback anchor text), price (.result-price, .price), link (first anchor href)
- Filter logic skipped items whose title was 'nothing found' and required title + link
- Script returned an empty list [] with success: true, exit_code 0 (no JavaScript error)
- Browser workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d

## Concepts
- web scraping
- browser automation
- DOM selectors
- Craigslist search scraping
- GPU price monitoring
- empty results debugging

_Importance: 3 · Confidence: 1_
