---
type: CommandRun
title: Inspected _STATUS_PATTERNS in orders.py
description: Grep of amazon-access orders.py for order-status regex mappings
resource: agentmemory://observation/obs_my1hmekj_60985e95f003
tags: ["order status parsing", "regex pattern matching", "Amazon order tracking", "HTML DOM node classes", "commandrun"]
timestamp: 2026-12-24T11:37:54.499841+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent grepped orders.py to locate the order-status regex table and the status extraction helper. This reveals how Amazon order statuses are classified from page text and which DOM element is preferred when extracting the status.

## Facts
- _STATUS_PATTERNS is defined at line 48 of orders.py as a tuple of (re.Pattern, label) pairs matched case-insensitively, mapping text to status labels.
- Patterns include: out for delivery → Out for delivery; delivered → Delivered; now arriving/arriving → Arriving; preparing for shipment → Preparing for shipment; not yet shipped → Not yet shipped; in transit → In transit; shipped → Shipped; return complete → Return complete; returned → Returned; refunded → Refunded; cancel+ed → Cancelled; order received → Order received.
- Lines 115-118 contain a helper that iterates _STATUS_PATTERNS and returns the first matching label, or None when nothing matches.
- _status_for(scope: Node) at line 121 scans child nodes for classes containing delivery, shipment, order-status, or status tokens, using that element preferentially and falling back to the whole scope.

## Concepts
- order status parsing
- regex pattern matching
- Amazon order tracking
- HTML DOM node classes

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py`

_Importance: 3 · Confidence: 1_
