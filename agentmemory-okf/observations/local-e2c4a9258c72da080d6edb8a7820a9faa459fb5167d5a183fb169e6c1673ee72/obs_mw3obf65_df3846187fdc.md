---
type: CommandRun
title: Opened eBay used RTX 3090 24GB search, sorted by price
description: Browser automation task (cron workspace) to check used RTX 3090 pricing on eBay
resource: agentmemory://observation/obs_mw3obf65_df3846187fdc
tags: ["browser automation", "web scraping", "eBay search query parameters", "GPU price monitoring", "cron job", "commandrun"]
timestamp: 2026-11-05T15:01:27.049425+00:00
source: agentmemory
session_id: local-e2c4a9258c72da080d6edb8a7820a9faa459fb5167d5a183fb169e6c1673ee72
importance: 3
confidence: 1
---
# Summary

The agent opened an eBay search for used RTX 3090 24GB GPUs sorted by lowest price plus shipping, as part of a scheduled cron browser task. The browser action succeeded, but page_info() produced no output, so no listing data or prices were captured in this observation and the page contents would need to be queried separately.

## Facts
- Navigated to https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- Query params: _nkw=rtx 3090 24gb (keywords), _sop=15 (sort by price + shipping lowest), LH_ItemCondition=3000 (used condition filter)
- Called new_tab(), wait_for_load(), then page_info() in sequence
- Tool reported success: true, exit_code 0, but output string was empty (page_info returned nothing)
- Ran in a cron-scoped browser-use workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b6fe9393dba7410b9bdbcd8e993c0e50

## Concepts
- browser automation
- web scraping
- eBay search query parameters
- GPU price monitoring
- cron job

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b6fe9393dba7410b9bdbcd8e993c0e50`

_Importance: 3 · Confidence: 1_
