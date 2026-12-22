---
type: FileRead
title: Amazon order parsing module with defensive models and parsers
description: Source file content for structured Order models and Amazon order-page parsers
resource: agentmemory://observation/obs_mxuepahe_a2cd61397c71
tags: ["Amazon order parsing", "Python dataclasses", "regex-based extraction", "HTML DOM parsing", "defensive parsing", "ASIN extraction", "layout change detection", "recommendation filtering", "fileread"]
timestamp: 2026-12-19T12:41:47.090673+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 3
confidence: 1
---
# Summary

A file read returned the source of a Python module that models and parses Amazon order pages. It emphasizes semantic anchoring, strict LayoutChangedError behavior, and filtering recommendation content so ASINs are not mistaken for order items. The module converts DOM nodes into Order objects with to_dict() JSON output.

## Facts
- The module provides structured Order models and defensive parsers for Amazon order pages.
- Parsers anchor on semantic evidence such as order ids, ORDER PLACED/TOTAL labels, data-* attributes, and product links carrying an ASIN, rather than generated CSS class names.
- Unparseable order pages raise LayoutChangedError instead of returning a partial best guess.
- Recommendation and cross-sell content such as Buy it again and sponsored rows is excluded so their ASIN links never become order items.
- Callers receive Order objects with a to_dict() JSON shape; the module never returns raw HTML.
- ORDER_ID_RE matches the pattern three digits, hyphen, seven digits, hyphen, seven digits.
- ASIN_RE extracts a 10-character ASIN from paths containing /dp/, /gp/product/, or /gp/aw/d/.
- Status patterns are ordered so the first match wins and cover Out for delivery, Delivered, Arriving, Preparing for shipment, Not yet shipped, In transit, Shipped, Return complete, Returned, Refunded, Cancelled, and Order received.
- Tracking detection uses regexes for ship-track, progress-tracker, /track, and tracking URLs plus tracking numbers such as 1Z, TBA, carrier-prefixed, and 12-22 digit values.
- Carrier matching includes Amazon Logistics, Amazon, UPS, USPS, FedEx, DHL, OnTrac, and LaserShip.
- Helper functions include _collapse, _first_match, _first_group, and _asin_from_href; a title-noise regex filters labels like Buy it again, See more, View order, Order details, Add to cart, Buy now, Shop now, Track package, and Get product support.

## Concepts
- Amazon order parsing
- Python dataclasses
- regex-based extraction
- HTML DOM parsing
- defensive parsing
- ASIN extraction
- layout change detection
- recommendation filtering

_Importance: 3 · Confidence: 1_
