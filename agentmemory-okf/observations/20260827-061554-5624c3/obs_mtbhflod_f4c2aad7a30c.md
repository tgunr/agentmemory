---
type: FileRead
title: Read paypal_crossref.py transaction matching logic
description: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py lines 140-159
resource: agentmemory://observation/obs_mtbhflod_f4c2aad7a30c
tags: ["transaction reconciliation", "PayPal USAA matching", "cuadratura de transacciones", "fileread"]
timestamp: 2026-08-27T12:11:47.170602+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

Read a section of paypal_crossref.py that implements PayPal-to-USAA transaction reconciliation. The code builds matched and unmatched record dictionaries with match_status flags, handling both sides of the cross-reference. File is 274 lines total; this read captured lines 140-159.

## Facts
- File path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- File size: 9923 bytes, total lines: 274, read was truncated
- Matched records get fields: usaa_original_description, usaa_amount, usaa_account, usaa_category, usaa_status, source_pdf, match_status="matched"
- Unmatched PayPal records get match_status="unmatched_paypal", reason="no_usaa_match", with formatted paypal_fees and paypal_total
- Lines 151-160 iterate usaa_rows to collect unmatched USAA transactions by row id

## Concepts
- transaction reconciliation
- PayPal USAA matching
- cuadratura de transacciones

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 4 · Confidence: 1_
