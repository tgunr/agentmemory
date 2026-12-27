---
type: file_edit
title: Expand footer-noise filter in paypal_crossref.py
description: analysis/paypal_crossref.py transaction parsing
resource: agentmemory://observation/obs_mtbnm1za_b9f86e57eaf0
tags: ["regex line-capture noise filtering", "transaction parsing", "file_edit"]
timestamp: 2026-08-27T15:04:45.956867+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

The footer/footnote noise filter in the transaction-parsing loop was broadened. Previously only two phrases were skipped; now six phrases are checked, catching additional boilerplate that the regex line-capture was picking up. This prevents spurious transaction rows from being recorded.

## Facts
- File edited: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Replaced two-condition check ("For each transaction" or "In case of errors") with tuple of 6 noise phrases checked via any()
- Added phrases: "error, so that you will", "We must hear from you", "so that you will have the use", "the amount you think is in"
- Lint status: ok

## Concepts
- regex line-capture noise filtering
- transaction parsing

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 4 · Confidence: 1_
