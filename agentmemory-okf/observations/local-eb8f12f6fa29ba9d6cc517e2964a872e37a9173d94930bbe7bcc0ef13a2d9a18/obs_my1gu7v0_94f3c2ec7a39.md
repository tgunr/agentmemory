---
type: CommandRun
title: Amazon order-history HTML probe failed on Money.display
description: Probed /tmp/amazon_probe2.html and parsed 10 orders, then hit AttributeError.
resource: agentmemory://observation/obs_my1gu7v0_94f3c2ec7a39
tags: ["Amazon order history parsing", "HTML keyword probing", "Python AttributeError", "Money object", "order pagination", "commandrun"]
timestamp: 2026-12-24T11:15:59.436537+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A terminal probe examined Amazon order-history HTML and confirmed the parser extracts 10 orders and pagination metadata. The run failed only while printing total display text because the Money object lacks a display attribute. This is useful for adapting the output logic without re-parsing the HTML.

## Facts
- The probe HTML file /tmp/amazon_probe2.html is 1055136 characters long.
- Keyword counts in the HTML: order-card 50, next 161, orderId 28, your-orders-content-container 2; ordersContainer, Show more, show-more, and OrderDetails were 0.
- parse_order_history returned 10 orders with has_more False and next_url https://www.amazon.com/your-orders/orders?page=1&ref_=ppx_yo2ov_dt_b_pagination_1_2.
- Printing o.total.display raised AttributeError: 'Money' object has no attribute 'display', causing exit 1.
- The heredoc command was flagged for script execution and auto-approved by a previously saved always approval.

## Concepts
- Amazon order history parsing
- HTML keyword probing
- Python AttributeError
- Money object
- order pagination

## Files
- `/tmp/amazon_probe2.html`

_Importance: 5 · Confidence: 1_
