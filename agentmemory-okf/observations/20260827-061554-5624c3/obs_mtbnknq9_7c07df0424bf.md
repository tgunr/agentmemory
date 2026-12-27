---
type: FileRead
title: Read PayPal cross-reference PDF parser script
description: Lines 29-103 of paypal_crossref.py showing transaction extraction logic
resource: agentmemory://observation/obs_mtbnknq9_7c07df0424bf
tags: ["PDF text extraction", "regex parsing", "PayPal statement parsing", "pdfplumber", "financial data extraction", "fileread"]
timestamp: 2026-08-27T15:03:40.830569+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Read lines 29-103 of paypal_crossref.py, which contains a PDF transaction parser for PayPal/USAA statements. The script extracts transaction records using regex pattern matching on PDF text, identifies merchants from surrounding lines, and normalizes text for cross-referencing. File is 321 lines total; output was truncated at line 103.

## Facts
- File path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- File size: 11636 bytes, 321 total lines; read offset 29 with limit 75 (lines 29-103)
- Code uses pdfplumber to open PDFs and iterate pages
- Regex matches transaction lines: date, description, USD, amount, fees, total
- Merchant name extracted from following lines until next date pattern, skipping known headers/footers
- Transactions stored with date, description, amount, fees, total, source_pdf fields
- normalize_text function begins at line 101

## Concepts
- PDF text extraction
- regex parsing
- PayPal statement parsing
- pdfplumber
- financial data extraction

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 3 · Confidence: 1_
