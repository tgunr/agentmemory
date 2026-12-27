---
type: CommandRun
title: Inspect Amazon order JSONL: status/year counts and sample order
description: Python heredoc script processed /tmp/amazon_orders_all.jsonl to summarize orders
resource: agentmemory://observation/obs_my1hlkv3_6df6af6672d6
tags: ["Amazon order export parsing", "JSONL processing", "Python Counter distribution", "deduplication by order_id", "commandrun"]
timestamp: 2026-12-24T11:37:15.999305+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The script summarized a large Amazon order export, showing that most orders are Cancelled and that 2026/2025 dominate the dataset. This established the data schema and quality issues (null item prices/quantities, high cancellation rate) for downstream analysis.

## Facts
- Deduplicated orders by order_id from JSONL records, each line containing an 'orders' array
- Status distribution over 485 unique orders: Cancelled 353, Delivered 70, Returned 40, Return complete 19, Refunded 2, In transit 1
- Year distribution: 2026 152, 2025 139, 2023 120, 2024 74
- Sample 2023-01-29 order: id 111-4440646-2985828, total $61.66 USD, status Cancelled, items include Ferrule Crimping Tool Kit (ASIN B09XJCZHPB) and WEKESIGO 1550PCS 2.54mm Dupont connector kit; item quantity and price fields are null
- Order schema includes order_id, order_date (YYYY-MM-DD), date_text (e.g. January 29, 2023), nested total with amount/currency/display, status, and items with title/asin/quantity/price/url
- Heredoc script execution was auto-approved via a previously saved 'always' approval

## Concepts
- Amazon order export parsing
- JSONL processing
- Python Counter distribution
- deduplication by order_id

## Files
- `/tmp/amazon_orders_all.jsonl`

_Importance: 3 · Confidence: 1_
