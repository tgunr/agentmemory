---
type: CommandRun
title: ebay search for used RTX 3090 24GB (browser)
description: Opened eBay search sorted by lowest price, used items only
resource: agentmemory://observation/obs_mwnogul9_cead4b09566a
tags: ["browser automation", "web scraping", "eBay search query", "GPU price monitoring", "cron job", "commandrun"]
timestamp: 2026-11-19T15:01:03.832948+00:00
source: agentmemory
session_id: local-99d780213460d3ee55fba370ea4fd0170191de402f7cebae812b0eaf0a929ba0
importance: 3
confidence: 1
---
# Summary

An automated cron job opened an eBay search for used RTX 3090 24GB GPUs sorted by lowest price plus shipping, then waited for load and requested page info. The call succeeded but returned no output text, so the listing data was not captured in this observation and would need a follow-up extraction/read step.

## Facts
- Executed browser code: new_tab, wait_for_load(), page_info()
- URL: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- _sop=15 = sort by price + shipping lowest; LH_ItemCondition=3000 = used condition
- Result: success=true, exit_code=0, output field empty (no page_info text captured)
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_d022b58e78c44d5bbc6d21c00642ce0e
- Runs under a cron profile (ollama) browser-use workspace

## Concepts
- browser automation
- web scraping
- eBay search query
- GPU price monitoring
- cron job

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_d022b58e78c44d5bbc6d21c00642ce0e`

_Importance: 3 · Confidence: 1_
