---
type: CommandRun
title: Extracted PayPal statement text via SSH using pdfplumber
description: Ran python3 script on pro.local to read first 3 pages of Jan 2026 PayPal PDF statement
resource: agentmemory://observation/obs_mtbhb4i7_5bdd6071def7
tags: ["pdfplumber", "PDF text extraction", "SSH command execution", "financial statement parsing", "commandrun"]
timestamp: 2026-08-27T12:08:18.204702+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

An SSH command was run on pro.local to extract text from a PayPal January 2026 statement PDF using pdfplumber. The script printed page count and text from the first three pages, revealing 4 pages of account activity with multiple pre-approved and express checkout payments funded through a USAA checking account. This matters as a data extraction step for financial statement processing.

## Facts
- Command executed over SSH on host pro.local
- PDF path: ~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf
- Library used: pdfplumber with Python 3
- Statement period: Jan 1, 2026 - Jan 31, 2026
- Account holder: Carlton, Dave; PayPal ID: davec@mac.com
- Document has 4 pages total
- Transactions include Google LLC (-17.91), Atlassian US (-42.40), Peacock TV (-11.90), PayPal Inc (-47.36), ETSY INC (-2.86, -5.40), Graphiqly (-29.99), Microsoft (-2.15), GoDaddy (-22.19), HelloFresh (-0.18, -36.93, -50.96), Scrolller Inc (-42.00)
- All transactions funded via USAA FEDERAL SAVINGS BANK Checking x-5479

## Concepts
- pdfplumber
- PDF text extraction
- SSH command execution
- financial statement parsing

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf`

_Importance: 4 · Confidence: 1_
