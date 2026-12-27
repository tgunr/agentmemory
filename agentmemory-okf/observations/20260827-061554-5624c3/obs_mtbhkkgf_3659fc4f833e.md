---
type: CommandRun
title: PayPal cross-reference analysis executed via SSH
description: ssh pro.local running paypal_crossref.py
resource: agentmemory://observation/obs_mtbhkkgf_3659fc4f833e
tags: ["PayPal USAA reconciliation", "transaction cross-reference analysis", "CSV export reporting", "reconciliación PayPal USAA", "commandrun"]
timestamp: 2026-08-27T12:15:38.847713+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A PayPal-to-USAA transaction cross-reference script was run remotely via SSH on pro.local. The analysis found 51 PayPal transactions with zero matches against 600 unmatched USAA transactions, and generated CSV and Markdown outputs in the USAA exports and analysis directories.

## Facts
- PayPal transactions: 51
- Matched: 0
- Unmatched PayPal: 51
- Unmatched USAA: 600
- PayPal CSV: /Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv
- Cross reference CSV: /Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv
- Markdown report: /Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md
- Exit code: 0, no errors

## Concepts
- PayPal USAA reconciliation
- transaction cross-reference analysis
- CSV export reporting
- reconciliación PayPal USAA

## Files
- `~/Documents/Finance/USAA/analysis/paypal_crossref.py`
- `/Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `/Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`
- `/Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md`

_Importance: 5 · Confidence: 1_
