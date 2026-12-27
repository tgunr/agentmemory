---
type: CommandRun
title: Scanned Amazon orders for computer/hardware items (198 matches)
description: Python3 JSONL parse and broad regex title filter over /tmp/amazon_orders_all.jsonl
resource: agentmemory://observation/obs_my1hoff4_cb4cf33a0a8a
tags: ["JSONL parsing", "regex keyword filtering", "Amazon order data", "computer hardware", "false positive matching", "commandrun"]
timestamp: 2026-12-24T11:39:28.912010+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

A terminal script parsed all Amazon order records, de-duplicated them by order ID, and filtered line items with a broad computer-hardware keyword regex. It returned 198 matches, mostly genuine electronics purchases but also many false positives. This shows the dataset contains relevant hardware orders but the matching rule needs narrowing.

## Facts
- Script read /tmp/amazon_orders_all.jsonl, de-duplicated by order_id across rows, then matched item titles with a wide regex of computer/hardware keywords (laptop, SSD, GPU, monitor, keyboard, router, etc.).
- 198 orders matched; output sorted by order_date descending and printed date, order ID, total, item title, and ASIN.
- Genuine hardware examples: OWC 2TB Envoy Ultra Thunderbolt 5 portable SSD enclosure (2026-12-17, order 111-8591895-2436247), SIX 512GB SATA 2.5 SSD at $137.44 (2026-12-17, order 111-2939487-6103405), Apple Magic Keyboard with Touch ID at $164.24 (2026-11-12, order 114-0018022-5181832).
- Keyword matching produced false positives such as 3M double-sided tape, Shilajit supplement, Bose ear pads/batteries, and soldering iron tips, so the regex is noisy.
- Tool output was truncated after about 14 result lines, so the full 198-hit list was not visible.

## Concepts
- JSONL parsing
- regex keyword filtering
- Amazon order data
- computer hardware
- false positive matching

## Files
- `/tmp/amazon_orders_all.jsonl`

_Importance: 4 · Confidence: 1_
