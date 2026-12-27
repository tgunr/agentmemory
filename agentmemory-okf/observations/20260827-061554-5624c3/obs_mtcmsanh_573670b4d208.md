---
type: FileRead
title: Read PayPal cross-reference merchant parsing logic
description: Lines 50-94 of paypal_crossref.py showing merchant name extraction from USAA statement text
resource: agentmemory://observation/obs_mtcmsanh_573670b4d208
tags: ["Python text parsing", "regex line matching", "PayPal transaction parsing", "bank statement parsing", "merchant name extraction", "fileread"]
timestamp: 2026-08-28T07:29:23.690942+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Read the merchant-extraction section of a Python script that cross-references PayPal transactions with USAA bank statements. The logic scans lines after each transaction description to capture a merchant name, ignoring account header/footer boilerplate, then appends it to the description. This is relevant for refining transaction parsing and deduplication.

## Facts
- File /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py has 347 lines total (12570 bytes); this read covered lines 50-94
- Merchant detection loops j from i+1 over subsequent lines and breaks when a line matches the date regex ^\\d{2}/\\d{2}/\\d{4}\\s+ (a new transaction starts)
- Lines starting with known boilerplate (USAA FEDERAL SAVINGS BANK, Checking, USD, ID:, PayPal Balance, Page, Contact us, ACCOUNT ACTIVITY, PAYPAL ACCOUNT, ACCOUNT STATEMENTS, Statement Period, This document, Transactions paid, In case of errors, bullet/number list markers, Tell us, We will, If we) are skipped; any other non-empty line is assigned as merchant
- full_description is built as description.strip() plus " - {merchant}" when a merchant was found
- A _bad tuple of footer/footnote strings (e.g. "For each transaction", "In case of errors", "error, so that you will", "We must hear from you") is used to skip leftover noise from regex line capture

## Concepts
- Python text parsing
- regex line matching
- PayPal transaction parsing
- bank statement parsing
- merchant name extraction

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 3 · Confidence: 1_
