---
type: CommandRun
title: PayPal cross-reference analysis via SSH
description: Remote execution of paypal_crossref.py on pro.local
resource: agentmemory://observation/obs_mtbl4img_1b745e73e908
tags: ["PayPal USAA reconciliation", "financial transaction cross-reference", "Python data analysis", "SSH remote execution", "commandrun"]
timestamp: 2026-08-27T13:55:08.485810+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python cross-reference script was executed via SSH on pro.local to reconcile PayPal transactions against USAA records. The analysis found 51 PayPal transactions with zero matches against 600 unmatched USAA transactions, generating CSV and Markdown reports in the USAA exports directory.

## Facts
- PayPal transactions processed: 51
- Matched transactions: 0
- Unmatched PayPal transactions: 51
- Unmatched USAA transactions: 600
- PayPal CSV: /Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv
- Cross reference CSV: /Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv
- Markdown report: /Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md
- Command exit code: 0

## Concepts
- PayPal USAA reconciliation
- financial transaction cross-reference
- Python data analysis
- SSH remote execution

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`
- `/Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `/Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`
- `/Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md`

_Importance: 5 · Confidence: 1_
