---
type: CommandRun
title: Inspected Amazon orders HTML for order-card structure
description: Python script using amazon_access.htmldom.parse_html on /tmp/amz_orders_p0.html
resource: agentmemory://observation/obs_my1hnlth_3f1d07b1d3e0
tags: ["HTML parsing", "Amazon orders scraping", "htmldom", "order-card DOM structure", "data-order-id attribute", "regex text normalization", "cancellation detection", "commandrun"]
timestamp: 2026-12-24T11:38:50.549994+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

The agent ran a Python HTML-parse probe to inspect how Amazon order cards are structured in /tmp/amz_orders_p0.html using the amazon-access htmldom parser. It confirmed the order-card selector works but data-order-id attributes are absent, so order IDs must be pulled from "Order #" text. These findings inform the parsing logic for extracting order details and detecting cancellations.

## Facts
- Command ran Python from ~/.venvs/amazon-access/bin/python, inserting /Users/davec/.hermes/amazon-access-src/amazon-access/src into sys.path and importing amazon_access.htmldom.parse_html
- Found 10 nodes matching class 'order-card' or attribute 'data-order-id' in /tmp/amz_orders_p0.html
- First match is inline JavaScript (~158,558 chars), not an order card; remaining cards are 2.8K–6K chars of text
- data-order-id attributes are all None; order numbers must be extracted from "Order #" text in the card
- Orders shown are dated Dec 17–21, 2026, shipping to David Carlton, 11060 N NORTHRIDGE DR CONROE, TX 77303-2452
- Order numbers/totals: 111-8330725-6571411 $10.81; 114-0497921-7259427 $20.56; 112-7204747-5309823 $23.78; 112-5943503-9643423 $140.71; 111-2939487-6103405 $137.44; 111-8591895-2436247 (no total shown)
- Card markup includes JS that checks the shipment-status text node only (not the whole card) to detect cancelled orders, avoiding false positives from product titles containing "cancelled"

## Concepts
- HTML parsing
- Amazon orders scraping
- htmldom
- order-card DOM structure
- data-order-id attribute
- regex text normalization
- cancellation detection

## Files
- `/tmp/amz_orders_p0.html`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src`

_Importance: 5 · Confidence: 1_
