---
type: CommandRun
title: Inspected lookup.py pagination and order lookup logic
description: Terminal grep for page, limit, has_more, and next in Amazon lookup.py
resource: agentmemory://observation/obs_my1gts5r_71e906ec9b94
tags: ["Python", "Amazon order history", "pagination", "URL deduplication", "browser automation", "ReadOnlyPage", "order lookup", "commandrun"]
timestamp: 2026-12-24T11:15:39.087987+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

The inspection showed lookup.py implements paginated Amazon order-history lookup with URL deduplication, limit enforcement, and a fallback search path when direct detail access fails. This behavior is important for preserving pagination, audit, and failure-evidence behavior in later edits.

## Facts
- Ran a terminal grep for page, limit, has_more, and next in ~/.hermes/amazon-access-src/amazon-access/src/amazon_access/lookup.py; exit_code 0 and no error.
- list_recent_orders uses a default limit of 10, requires an integer limit between 1 and 100, and raises ValueError outside that range.
- Order listing follows /gp/css/order-history pagination with next_url and a seen_urls set, stops when next_url is empty or the requested limit is reached, and uses parsed.has_more.
- The result includes count, pages_fetched, has_more, and truncated orders; it audits lookup.list with order count and page count.
- Helper _readonly wraps the runtime page in ReadOnlyPage using config.max_pages_per_run, while _fetch calls page.goto and page.content.
- _details_direct fetches order details and returns None if Amazon bounces to the history page; _search_history paginates order history and then fetches matching detail_url pages.

## Concepts
- Python
- Amazon order history
- pagination
- URL deduplication
- browser automation
- ReadOnlyPage
- order lookup

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/lookup.py`

_Importance: 4 · Confidence: 1_
