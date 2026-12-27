---
type: file_edit
title: Improved PayPal-USAA matching logic in paypal_crossref.py
description: Replaced strict date-equality matching with amount + nearest-date tie-break
resource: agentmemory://observation/obs_mtbnlj1i_59816db1ca47
tags: ["transaction matching", "amount-based reconciliation", "date tolerance matching", "file_edit"]
timestamp: 2026-08-27T15:04:21.410242+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

Updated the PayPal-to-USAA cross-reference matching to account for the real-world timing gap: PayPal authorizes on its own date while USAA posts days later. Instead of requiring exact date equality and a minimum description-word overlap, matching now keys on amount within $0.01 and tie-breaks by nearest unused USAA date (then description similarity). This should reduce false unmatched PayPal rows caused by posting delays.

## Facts
- File edited: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Old logic required USAA row date to exactly equal PayPal date and description overlap >= 1
- New logic matches by amount within $0.01 tolerance, no date equality requirement
- USAA posts days after PayPal authorizes; tie-break on nearest unused USAA date, then description similarity
- Candidates sorted by (abs days difference, -desc_sim) ascending, so nearest date + most similar description wins
- Amounts rounded to 2 decimals before comparison; parse_usaa_amount wrapped in try/except for bad dates
- Threshold changed from "candidates and top desc_sim >= 1" to "any candidates" (amount match suffices)
- Duplicate bank match handling preserved: if best row already used, mark as unmatched_paypal with reason duplicate_bank_match
- Lint passed with no errors

## Concepts
- transaction matching
- amount-based reconciliation
- date tolerance matching

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 6 · Confidence: 1_
