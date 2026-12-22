---
type: file_write
title: Money and date value parsing module written
description: Shared utility for order parsers handling currency and dates
resource: agentmemory://observation/obs_mxuenn3i_27a6f40ac054
tags: ["money parsing", "date parsing", "Decimal arithmetic", "regex", "order parsers", "file_write"]
timestamp: 2026-12-19T12:40:30.126205+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 5
confidence: 1
---
# Summary

A Python source module was written containing shared value parsing logic used by order parsers. It extracts money amounts using Decimal arithmetic with multi-currency symbol support, and parses dates in both month-first and day-first formats using regex patterns for full month names and abbreviations. The operation completed successfully in 1749ms.

## Facts
- Python module for parsing money amounts and date strings from raw text
- Supports currencies USD, CAD, AUD, GBP, EUR, JPY with symbols US$, C$, A$, $, £, €, ¥
- Money dataclass uses Decimal for amounts and includes currency code with to_dict and __str__ methods
- DateMatch dataclass holds parsed date and original text, supports month-first and day-first formats
- Functions provided: find_money, all_money, strip_money, find_date
- Tool call completed successfully in 1749ms with no errors
- Task ID: bd41b94d-126a-48bc-8d50-666e103cb071

## Concepts
- money parsing
- date parsing
- Decimal arithmetic
- regex
- order parsers

## Files
- `order_parsers/value_parsing.py`

_Importance: 5 · Confidence: 1_
