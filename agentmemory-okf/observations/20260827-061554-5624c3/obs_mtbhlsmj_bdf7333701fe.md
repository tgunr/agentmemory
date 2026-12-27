---
type: CommandRun
title: Extracted transaction lines from PayPal PDF via SSH
description: Ran pdfplumber regex scan on pro.local
resource: agentmemory://observation/obs_mtbhlsmj_bdf7333701fe
tags: ["pdfplumber PDF text extraction", "financial statement parsing", "regex transaction matching", "SSH remote command execution", "commandrun"]
timestamp: 2026-08-27T12:16:36.129109+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

Connected via SSH to pro.local and used pdfplumber to extract text from the first page of a PayPal statement PDF. A regex pattern identified 7 transaction lines out of 50 total lines, indicating successful parsing of financial records from the document.

## Facts
- SSH connected to pro.local and executed a Python script using pdfplumber
- PDF path: ~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf
- Page 1 contains 50 total lines of extracted text
- 7 lines matched the transaction regex pattern (MM/DD/YYYY date, USD currency, dollar amounts)
- Command completed with exit code 0 and no errors

## Concepts
- pdfplumber PDF text extraction
- financial statement parsing
- regex transaction matching
- SSH remote command execution

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf`

_Importance: 4 · Confidence: 1_
