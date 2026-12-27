---
type: FileRead
title: Read orders.py status/money parsing helpers
description: Inspected lines 100-145 of orders.py in the amazon-access parser package
resource: agentmemory://observation/obs_my1hmakq_b7f788f0a4ff
tags: ["HTML parsing", "Node tree ancestor traversal", "CSS class exclusion tokens", "regex label extraction", "money parsing", "Amazon order scraping", "fileread"]
timestamp: 2026-12-24T11:37:49.322336+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent inspected helper functions in orders.py that extract order status and monetary amounts from parsed Node trees. These functions determine how delivery status and labeled price fragments are located during order parsing.

## Facts
- Command read lines 100-145 of orders.py in ~/.hermes/amazon-access-src/amazon-access/src/amazon_access
- _is_ancestor checks whether any parent in node.ancestors() equals the given ancestor node
- _in_excluded_region scans the node and all its ancestors, joining and lowercasing classes, returning True if any _EXCLUDED_CLASS_TOKENS appears
- _status_from iterates _STATUS_PATTERNS and returns the first regex match label, else None
- _status_for prefers elements whose classes contain delivery, shipment, order-status, or status, then falls back to the whole scope text
- _labeled_fragment finds a label with a case-insensitive regex using lookarounds and returns up to 60 characters after the label
- _labeled_money applies _labeled_fragment and returns find_money of the fragment or None

## Concepts
- HTML parsing
- Node tree ancestor traversal
- CSS class exclusion tokens
- regex label extraction
- money parsing
- Amazon order scraping

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/orders.py`

_Importance: 3 · Confidence: 1_
