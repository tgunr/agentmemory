---
type: CommandRun
title: Amazon order harvest failed on page 16 due to layout change
description: Ran /tmp/amazon_harvest_all.py via ~/.venvs/amazon-access/bin/python
resource: agentmemory://observation/obs_my1h1suh_6816454dbd41
tags: ["web scraping", "Amazon orders", "LayoutChangedError", "order history harvesting", "HTML parsing", "commandrun"]
timestamp: 2026-12-24T11:21:53.225016+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

The Amazon order harvesting script ran for about 85 seconds, successfully parsing 152 orders across 16 pages for year 2026, then crashed on page 16 when Amazon's page layout changed and no order cards were recognised. The LayoutChangedError in orders.py halted the harvest, indicating the scraper's HTML selectors need updating to match the current Amazon order page structure.

## Facts
- Command removed /tmp/amazon_orders_all.jsonl and /tmp/amazon_orders_progress.txt before executing the harvest script
- Script successfully harvested 152 orders for year 2026 across pages 0-15 (10 orders per page, last page had 2)
- Failed on year-2026:page-16 with LayoutChangedError: orders page contained no recognisable order cards; layout may have changed
- Error raised in /Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py at line 424 in parse_order_history
- Exit code 1, duration 85524 ms, task_id local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18

## Concepts
- web scraping
- Amazon orders
- LayoutChangedError
- order history harvesting
- HTML parsing

## Files
- `/tmp/amazon_harvest_all.py`
- `/tmp/amazon_orders_all.jsonl`
- `/tmp/amazon_orders_progress.txt`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py`

_Importance: 5 · Confidence: 1_
