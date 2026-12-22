---
type: file_write
title: Wrote PayPal-to-USAA cross-reference script
description: analysis/paypal_crossref.py
resource: agentmemory://observation/obs_mtbhbqrw_a40a0345c773
tags: ["PDF text extraction", "transaction cross-referencing", "CSV processing", "finance data analysis", "pdfplumber", "file_write"]
timestamp: 2026-08-27T12:08:47.139228+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python script was written to extract PayPal transactions from statement PDFs and cross-reference them with USAA bank data. It uses pdfplumber to parse PDF text, normalizes descriptions for matching, matches transactions by date and amount, and exports matched/unmatched results as CSV and Markdown reports.

## Facts
- Created /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py (9692 bytes)
- Script extracts PayPal transactions from raw/paypal-2026/statement-*.pdf using pdfplumber
- Writes exports/paypal_transactions.csv with date, description, amount, fees, total, source_pdf
- Cross-references PayPal rows against processed/usaa_combined.csv by date + amount + normalized description
- Outputs exports/usaa_paypal_crossref.csv and analysis/usaa_paypal_crossref.md
- Lint status ok, verified true, directories created

## Concepts
- PDF text extraction
- transaction cross-referencing
- CSV processing
- finance data analysis
- pdfplumber

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
