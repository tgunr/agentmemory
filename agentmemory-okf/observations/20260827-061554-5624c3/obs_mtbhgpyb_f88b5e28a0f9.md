---
type: FileRead
title: Read paypal_crossref.py lines 132-151
description: Python script cross-referencing PayPal and USAA transactions
resource: agentmemory://observation/obs_mtbhgpyb_f88b5e28a0f9
tags: ["transaction reconciliation", "PayPal USAA cross-reference", "financial data matching", "fileread"]
timestamp: 2026-08-27T12:12:39.378779+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Read a section of a Python script that reconciles PayPal transactions against USAA bank transactions. The code builds matched record dictionaries combining PayPal and USAA fields with match_status "matched", and handles unmatched PayPal entries. The file is larger than the read window and continues at offset 152.

## Facts
- File path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- File is 283 lines total, 10157 bytes, read with offset=132 limit=20 showing lines 132-151
- Matched records include fields: paypal_date, paypal_description, paypal_amount, paypal_fees, paypal_total, usaa_date, usaa_description, usaa_original_description, usaa_amount, usaa_account, usaa_category, usaa_status, source_pdf, match_status set to "matched"
- Unmatched PayPal records are appended to unmatched_paypal list with paypal_date, paypal_description fields
- Read was truncated; hint suggests using offset=152 to continue reading

## Concepts
- transaction reconciliation
- PayPal USAA cross-reference
- financial data matching

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 3 · Confidence: 1_
