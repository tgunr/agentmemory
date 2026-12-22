---
type: CommandRun
title: Extracted USD chair prices from OKUP and VEVOR pages
description: Python parsing of cached pages okup_site and vevor using regex and price metadata
resource: agentmemory://observation/obs_mumngksc_b76496750f3c
tags: ["price scraping", "regex price extraction", "JSON-LD-style price fields", "meta og:price parsing", "USD currency parsing", "Python code execution", "commandrun"]
timestamp: 2026-09-29T12:25:40.665721+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

Executed Python to parse cached pages for chair prices using regex and structured price metadata. It returned USD pricing for both products, with meta/OG prices of 349.00 for OKUP M30 and 207.90 for the VEVOR chair, while generic dollar matches included many additional values.

## Facts
- Executed Python code defining prices(name, key) over pages keys okup_site and vevor; it reports FETCH FAIL when status is false and extracts title, currency, JSON-style price values, and meta/OG price amounts.
- OKUP M30 site title: M30 Office Chair – OKUP Furniture; currency set: USD; og:price amount: 349.00; JSON-style offers included 34900 repeatedly and 349.00; most common dollar matches: 349.00 (7), 999.00 (2), 599.00 (1).
- VEVOR chair title: VEVOR Reclining Office Chair with Footrest, Heavy Duty PU Leather Wide Office Chair, Big and Tall Ex; currency set: USD; og:price amount: 207.90; JSON-style offers included 207.90, 169.9, 19.95, 29.1, 33.26; most common dollar matches: 99.00 (5), 65 (3), 99 (2).
- The generic dollar regex captured multiple non-product-looking amounts, so meta/OG price values are cleaner signals for the main chair price.

## Concepts
- price scraping
- regex price extraction
- JSON-LD-style price fields
- meta og:price parsing
- USD currency parsing
- Python code execution

_Importance: 4 · Confidence: 1_
