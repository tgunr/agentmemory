---
type: CommandRun
title: Run PayPal/USAA cross-reference script on pro.local
description: Reconciles PayPal transactions against USAA bank records
resource: agentmemory://observation/obs_mtbnm7e5_deb994bb1965
tags: ["financial reconciliation", "PayPal/USAA cross-reference", "transaction matching", "commandrun"]
timestamp: 2026-08-27T15:04:52.970928+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

The cross-reference script reconciled all 47 PayPal transactions against USAA records with zero unmatched PayPal entries, while 553 USAA transactions remain unmatched (likely non-PayPal activity). Output CSVs and a Markdown report were generated on pro.local.

## Facts
- Script scp'd from /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py to pro.local:~/Documents/Finance/USAA/analysis/paypal_crossref.py
- Executed via ssh pro.local 'python3 ...' with 120s timeout
- PayPal transactions: 47; Matched: 47; Unmatched PayPal: 0; Unmatched USAA: 553
- Outputs written: /Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv, /Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv, /Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md
- Exit code 0, no errors

## Concepts
- financial reconciliation
- PayPal/USAA cross-reference
- transaction matching

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`
- `/Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `/Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`
- `/Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md`

_Importance: 4 · Confidence: 1_
