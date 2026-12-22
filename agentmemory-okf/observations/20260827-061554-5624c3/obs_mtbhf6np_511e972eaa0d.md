---
type: CommandRun
title: Grep for PayPal fees and total fields in crossref script
description: SSH to pro.local searching paypal_crossref.py
resource: agentmemory://observation/obs_mtbhf6np_511e972eaa0d
tags: ["PayPal cross-reference reconciliation", "CSV DictWriter fieldnames", "Python string formatting f-strings", "financial data pipeline", "commandrun"]
timestamp: 2026-08-27T12:11:27.642523+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local grepped the PayPal cross-reference analysis script for references to fees and total fields. The matches show the script parses fees and total as floats, writes them to CSV, formats them as two-decimal strings in paypal_fees/paypal_total keys, and uses them when recording unmatched PayPal transactions. This confirms how PayPal fee and total data flows through the reconciliation pipeline.

## Facts
- Command ran on pro.local via SSH targeting ~/Documents/Finance/USAA/analysis/paypal_crossref.py
- Line 52: "fees": float(fees_str)
- Line 53: "total": float(total_str)
- Line 87: CSV DictWriter fieldnames include date, description, amount, fees, total, source_pdf
- Lines 136-137: paypal_fees and paypal_total formatted as two-decimal strings from p['fees'] and p['total']
- Line 149: unmatched_paypal entries include paypal_fees, paypal_total, match_status, and reason no_usaa_match
- Lines 174-175: paypal_fees and paypal_total appear in a field list
- Exit code 0, no errors

## Concepts
- PayPal cross-reference reconciliation
- CSV DictWriter fieldnames
- Python string formatting f-strings
- financial data pipeline

## Files
- `~/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
