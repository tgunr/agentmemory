---
type: CommandRun
title: Check USAA/PayPal crossref CSV for unmatched and matched rows
description: SSH pro.local inspection of usaa_paypal_crossref.csv
resource: agentmemory://observation/obs_mtbnlwlp_599224d60d32
tags: ["CSV crossref reconciliation", "PayPal/USAA transaction matching", "commandrun"]
timestamp: 2026-08-27T15:04:38.987339+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Ran a Python script over the USAA/PayPal crossref CSV to list unmatched PayPal transactions and sample matched pairs. Found a single unmatched withdrawal (duplicate bank match) and verified a Google LLC PayPal payment correctly matched to a USAA PayPal Purchase.

## Facts
- File: ~/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv on pro.local
- One unmatched PayPal row: 2026-05-20, "User Initiated Withdrawal - error..." -50.00, reason duplicate_bank_match
- Matched sample: 2026-01-01 PayPal PreApproved Payment to Google LLC (-17.91) matched USAA 2026-01-05 PayPal Purchase -17.91 Uncategorized

## Concepts
- CSV crossref reconciliation
- PayPal/USAA transaction matching

## Files
- `~/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`

_Importance: 3 · Confidence: 1_
