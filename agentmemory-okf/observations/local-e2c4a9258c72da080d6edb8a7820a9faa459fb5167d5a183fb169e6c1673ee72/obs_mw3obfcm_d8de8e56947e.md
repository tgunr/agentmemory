---
type: CommandRun
title: Opened eBay used RTX 4080 Super search sorted by lowest price
description: Browser automation navigation to eBay search results for pricing scan
resource: agentmemory://observation/obs_mw3obfcm_d8de8e56947e
tags: ["browser automation", "browser-use", "eBay scraping", "price monitoring", "cron job", "GPU pricing", "commandrun"]
timestamp: 2026-11-05T15:01:27.283189+00:00
source: agentmemory
session_id: local-e2c4a9258c72da080d6edb8a7820a9faa459fb5167d5a183fb169e6c1673ee72
importance: 4
confidence: 1
---
# Summary

The agent used browser_exec to open an eBay search for used RTX 4080 Super GPUs, sorted by lowest total price (item + shipping), within an existing browser session. Navigation succeeded with exit code 0, but page_info() produced an empty output, so no listing data was captured from this call and the page probably needs to be inspected again. This is part of a cron-driven price-checking workflow.

## Facts
- Tool: browser_exec; hook: post_tool_call at 2026-11-05T15:01:27Z
- Navigated to https://www.ebay.com/sch/i.html?_nkw=rtx+4080+super&_sop=15&LH_ItemCondition=3000
- Query params: _nkw=rtx+4080+super (keyword), _sop=15 (sort by price + shipping lowest), LH_ItemCondition=3000 (used condition)
- Script called goto_url(), wait_for_load(), then page_info() in the same existing browser session
- Result: success=true, exit_code=0, but output string was empty (page_info() returned nothing)
- Browser-use workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b6fe9393dba7410b9bdbcd8e993c0e50

## Concepts
- browser automation
- browser-use
- eBay scraping
- price monitoring
- cron job
- GPU pricing

_Importance: 4 · Confidence: 1_
