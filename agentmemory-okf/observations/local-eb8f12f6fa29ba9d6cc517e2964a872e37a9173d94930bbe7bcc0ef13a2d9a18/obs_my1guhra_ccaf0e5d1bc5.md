---
type: FileRead
title: Read lookup.py order history and order detail methods
description: Inspection of lookup.py lines 85-135 in amazon-access source
resource: agentmemory://observation/obs_my1guhra_ccaf0e5d1bc5
tags: ["Python", "order history pagination", "order deduplication", "session expiry handling", "JSON-ready response", "fileread"]
timestamp: 2026-12-24T11:16:12.262507+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The terminal command read a focused section of lookup.py to understand the order-history API implementation. It showed pagination, deduplication, session-expiry handling, and input validation used by the lookup service.

## Facts
- lookup.py defines lookup methods for recent orders and individual order details; the inspected section includes constructor state, list_recent_orders, and the start of get_order_details.
- list_recent_orders takes limit default 10 and requires an integer limit between 1 and 100, raising ValueError otherwise.
- It loads a record, opens a runtime via runtime_factory, uses a readonly page, and paginates from {self.config.base_url}/gp/css/order-history.
- Pagination stops when the next URL repeats, the limit is reached, or no more pages exist; each fetch uses slug order-history-N and parses history into orders.
- Orders are deduplicated by order_id while preserving first-seen order; results are returned as a dict with region, count, pages_fetched, has_more, and orders as JSON-ready dicts.
- SessionExpiredError during order listing invalidates the session and re-raises; audit records lookup.list with orders and pages counts.
- get_order_details validates order_id against ORDER_ID_RE and expects the format 123-4567890-1234567.

## Concepts
- Python
- order history pagination
- order deduplication
- session expiry handling
- JSON-ready response

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/lookup.py`

_Importance: 3 · Confidence: 1_
