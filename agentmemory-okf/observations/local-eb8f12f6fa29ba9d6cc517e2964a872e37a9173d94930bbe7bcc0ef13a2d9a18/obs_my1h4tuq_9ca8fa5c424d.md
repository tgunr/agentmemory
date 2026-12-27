---
type: CommandRun
title: Amazon order harvest failed due to page layout change
description: Terminal command slept 120s then inspected harvest log and output JSONL
resource: agentmemory://observation/obs_my1h4tuq_9ca8fa5c424d
tags: ["Amazon order scraping", "LayoutChangedError", "web scraping layout change detection", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T11:24:14.498008+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A terminal command ran a 120-second delay then checked the Amazon harvest log and line count of the orders output file. The underlying Python scraper in amazon_access/orders.py raised LayoutChangedError because the Amazon orders page no longer contains recognisable order cards, indicating the site layout changed. Despite the scraper error, the shell command exited 0 and the JSONL output file has 16 order records.

## Facts
- Command executed: sleep 120; tail -5 /tmp/amazon_harvest_all.log; wc -l /tmp/amazon_orders_all.jsonl
- Script failed with LayoutChangedError in /Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py, line 424, parse_order_history
- Error message: orders page contained no recognisable order cards; layout may have changed
- /tmp/amazon_orders_all.jsonl contains 16 lines
- Command exit code 0, duration 121343 ms, status ok

## Concepts
- Amazon order scraping
- LayoutChangedError
- web scraping layout change detection
- terminal command execution

## Files
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py`
- `/tmp/amazon_orders_all.jsonl`
- `/tmp/amazon_harvest_all.log`

_Importance: 5 · Confidence: 1_
