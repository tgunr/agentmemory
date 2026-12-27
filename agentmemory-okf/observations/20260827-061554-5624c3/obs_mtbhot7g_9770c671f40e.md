---
type: file_write
title: PayPal to USAA cross-reference script created
description: Python script for extracting PayPal PDF transactions and cross-referencing with USAA bank data
resource: agentmemory://observation/obs_mtbhot7g_9770c671f40e
tags: ["PDF parsing", "financial data reconciliation", "CSV cross-referencing", "text normalization", "file_write"]
timestamp: 2026-08-27T12:18:56.846334+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

A Python script was created to automate extraction of PayPal transactions from statement PDFs and cross-reference them with USAA bank data. The script reads PayPal PDFs from raw/paypal-2026, matches against processed/usaa_combined.csv, and writes reconciled results to exports and analysis directories. Write was verified with successful lint check.

## Facts
- Wrote /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py (11,636 bytes)
- Script parses PayPal statement PDFs using pdfplumber and extracts date, description, amount, fees, total
- Cross-references PayPal transactions against USAA combined CSV using normalized text matching
- Outputs: exports/paypal_transactions.csv, exports/usaa_paypal_crossref.csv, analysis/usaa_paypal_crossref.md
- Directory structure: raw/paypal-2026, processed/usaa_combined.csv, analysis/, exports/
- Lint status ok, file verified after write

## Concepts
- PDF parsing
- financial data reconciliation
- CSV cross-referencing
- text normalization

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 6 · Confidence: 1_
