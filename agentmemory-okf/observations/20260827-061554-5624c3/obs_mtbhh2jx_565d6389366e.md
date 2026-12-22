---
type: FileRead
title: Read paypal_crossref.py matching logic (lines 110-139)
description: Cross-reference script matching PayPal transactions to USAA bank rows
resource: agentmemory://observation/obs_mtbhh2jx_565d6389366e
tags: ["transaction cross-referencing", "fuzzy matching by date amount description", "duplicate bank match handling", "PayPal USAA reconciliation", "fileread"]
timestamp: 2026-08-27T12:12:55.707048+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Read the core cross-referencing loop of paypal_crossref.py where PayPal transactions are matched against USAA bank rows using date equality, amount tolerance, and description word overlap. The code prevents reusing a USAA row for multiple PayPal matches and marks duplicates as unmatched.

## Facts
- File path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Lines read: 110-139 of 283 total lines; file size 10157 bytes; truncated
- Matching logic: match PayPal to USAA rows by equal date, amount within 0.01, and word-set description similarity >= 1
- Duplicate bank matches are rejected: row already in used_usaa set yields match_status "unmatched_paypal" with reason "duplicate_bank_match"
- Matched output fields include paypal_date, paypal_description, paypal_amount, paypal_fees, paypal_total, usaa_date, usaa_description

## Concepts
- transaction cross-referencing
- fuzzy matching by date amount description
- duplicate bank match handling
- PayPal USAA reconciliation

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
