---
type: FileRead
title: Read PayPal-to-USAA cross-reference script
description: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
resource: agentmemory://observation/obs_mtbhi8pt_a9e7d3b40a33
tags: ["PDF parsing with pdfplumber", "CSV transaction processing", "PayPal USAA transacciones cruzadas", "financial data reconciliation", "fileread"]
timestamp: 2026-08-27T12:13:50.348571+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Read a Python analysis script that automates extracting PayPal transactions from PDF statements and matching them against USAA bank transactions by date, amount, and description. The script generates CSV and Markdown cross-reference reports for finance reconciliation.

## Facts
- Python script extracts PayPal transactions from statement PDFs using pdfplumber and cross-references them with USAA bank data
- Input PayPal PDFs located at RAW/paypal-2026/statement-*.pdf; USAA combined data at PROCESSED/usaa_combined.csv
- Outputs: EXPORTS/paypal_transactions.csv, EXPORTS/usaa_paypal_crossref.csv, ANALYSIS/usaa_paypal_crossref.md
- PayPal line regex matches: date, description, USD amount, fees, total (e.g., "01/01/2026 PreApproved Payment Bill User Payment: Google LLC USD -17.91 0.00 -17.91")
- Uses normalize_text() for description matching and parse_usaa_amount() for USAA amount parsing
- Cross-reference lookup key built from date + amount + normalized description fragment
- File content was truncated after line ~104 during read

## Concepts
- PDF parsing with pdfplumber
- CSV transaction processing
- PayPal USAA transacciones cruzadas
- financial data reconciliation

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
