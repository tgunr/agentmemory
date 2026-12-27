---
type: FileRead
title: Read PayPal/USAA cross-reference matching code
description: Inspected reconciliation logic in paypal_crossref.py around lines 150-189
resource: agentmemory://observation/obs_mtbnkwxp_9dd5a5610b20
tags: ["Python", "transaction reconciliation", "PayPal-USAA matching", "duplicate bank match", "description word-set similarity", "fileread"]
timestamp: 2026-08-27T15:03:52.763198+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

The tool read a section of a Python reconciliation script that matches PayPal transactions to USAA bank rows by date, amount, and description similarity. The logic records duplicate bank matches as unmatched PayPal entries rather than reusing a USAA row, which is important for debugging cross-reference output and data quality.

## Facts
- Read /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py with limit 40 and offset 150; output covered lines 150-189 of 326 and was truncated, with a hint to continue at offset 190.
- The code sets amount_key to the absolute value of the PayPal amount and filters USAA rows by exact date and parsed amount difference no greater than 0.01.
- Candidate rows are scored by the size of the intersection between normalized description word sets from the PayPal and USAA entries, then sorted by descending score.
- A match is accepted only if the best candidate description score is at least 1 and the row has not already been used; deduplication uses Python id(best) and a used_usaa set.
- If the best candidate is already used, the PayPal transaction is added to unmatched_paypal with match_status unmatched_paypal and reason duplicate_bank_match; otherwise it is added to matched with PayPal and USAA fields including dates, descriptions, original description, amount, account, category, and status.

## Concepts
- Python
- transaction reconciliation
- PayPal-USAA matching
- duplicate bank match
- description word-set similarity

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 2 · Confidence: 1_
