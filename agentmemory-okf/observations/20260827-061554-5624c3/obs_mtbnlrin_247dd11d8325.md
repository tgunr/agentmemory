---
type: CommandRun
title: PayPal/USAA cross-reference analysis ran successfully
description: SSH to pro.local executed paypal_crossref.py
resource: agentmemory://observation/obs_mtbnlrin_247dd11d8325
tags: ["financial reconciliation", "PayPal cross-reference", "CSV export", "commandrun"]
timestamp: 2026-08-27T15:04:32.397321+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

The PayPal/USAA cross-reference script ran successfully over SSH on pro.local, matching 49 of 50 PayPal transactions against 551 USAA transactions. One PayPal transaction and 551 USAA transactions remain unmatched, with results written to CSV and Markdown report files.

## Facts
- 50 PayPal transactions processed
- 49 PayPal transactions matched to USAA records
- 1 PayPal transaction unmatched
- 551 USAA transactions unmatched
- PayPal CSV output: /Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv
- Cross-reference CSV output: /Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv
- Markdown report output: /Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md
- Exit code 0, no errors

## Concepts
- financial reconciliation
- PayPal cross-reference
- CSV export

## Files
- `/Users/davec/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `/Users/davec/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`
- `/Users/davec/Documents/Finance/USAA/analysis/usaa_paypal_crossref.md`

_Importance: 4 · Confidence: 1_
