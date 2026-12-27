---
type: FileRead
title: Read paypal_crossref.py PDF extraction logic
description: Lines 23-52 of /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
resource: agentmemory://observation/obs_mtbhkzs3_68663c6f1ed4
tags: ["PDF parsing", "pdfplumber", "regex transaction extraction", "PayPal statement processing", "fileread"]
timestamp: 2026-08-27T12:15:58.639860+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Read the paypal_crossref.py file which contains a function to extract PayPal transactions from PDF statements using pdfplumber. The function parses each page's text line-by-line with a regex capturing date, description, amount, fees, and total in USD, then returns a list of transaction dicts. The read was truncated, showing only lines 23-52 of 283.

## Facts
- File path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Function extract_paypal_pdf(path: Path) uses pdfplumber to open and parse PayPal PDF statements
- Regex matches lines like: 01/01/2026 PreApproved Payment Bill User Payment: Google LLC USD -17.91 0.00 -17.91
- Captured groups: date (MM/DD/YYYY), description, amount, fees, total in USD
- Transactions are appended as dicts with keys: date, description, amount, fees
- File is 283 lines total, 10214 bytes; read was truncated at line 52 (offset=53 to continue)

## Concepts
- PDF parsing
- pdfplumber
- regex transaction extraction
- PayPal statement processing

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 3 · Confidence: 1_
