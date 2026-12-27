---
type: file_write
title: Created subscriptions.py for recurring subscription detection
description: Script analyzes enriched USAA data to detect recurring merchant payments
resource: agentmemory://observation/obs_mtf28u0k_3c91df6dddb0
tags: ["subscription detection", "recurring payment analysis", "CSV data processing", "interval regularity check", "file_write"]
timestamp: 2026-08-30T00:17:41.872917+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

A new Python script was created to detect recurring subscriptions from enriched USAA transaction data. It groups transactions by merchant and amount, checks for regular intervals using a ±40% tolerance, and outputs both CSV and Markdown summaries with monthly cost estimates.

## Facts
- File written to /Users/davec/Documents/Finance/USAA/analysis/subscriptions.py
- Reads processed/usaa_combined_enriched.csv (requires paypal_merchant + refined_category)
- Writes exports/subscriptions.csv and exports/subscriptions.md
- Groups transactions by (merchant, rounded amount) with merchant preferring enriched PayPal merchant name
- Requires 2+ occurrences and regular intervals (all gaps within ±40% of average, avg gap ≥5 days)
- Cadence labels: weekly (~7d), biweekly (~14d), monthly (~30d), quarterly (~90d), irregular
- Output fields include merchant, amount, occurrences, first/last seen, avg interval, cadence, regular flag, account, category, total spent, monthly estimate
- Amount tolerance is exact penny match (rounded to 2 decimals) after absolute value

## Concepts
- subscription detection
- recurring payment analysis
- CSV data processing
- interval regularity check

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/subscriptions.py`

_Importance: 6 · Confidence: 1_
