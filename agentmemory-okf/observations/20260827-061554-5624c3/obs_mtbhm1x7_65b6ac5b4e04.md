---
type: CommandRun
title: Extracted PayPal PDF statement text via SSH
description: Ran pdfplumber on pro.local to read first 25 lines of January 2026 statement
resource: agentmemory://observation/obs_mtbhm1x7_65b6ac5b4e04
tags: ["PDF text extraction", "pdfplumber", "SSH remote execution", "financial statement parsing", "commandrun"]
timestamp: 2026-08-27T12:16:48.093879+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Successfully extracted the first 25 lines of a PayPal January 2026 statement PDF using pdfplumber over SSH on pro.local. The output reveals account holder details, statement period, dual-statement structure, and the beginning of transaction activity including Google, Atlassian, and Peacock TV payments funded through a USAA checking account.

## Facts
- SSH connection to pro.local executed python3 with pdfplumber
- PDF path: ~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf
- Statement period: Jan 1, 2026 - Jan 31, 2026
- Account holder: Carlton, Dave (davec@mac.com)
- Document contains two statements: PayPal account and PayPal Balance account
- First transactions: Google LLC -17.91 USD, Atlassian US, Inc. -42.40 USD, Peacock TV -11.90 USD
- Funding source: USAA FEDERAL SAVINGS BANK Checking x-5479
- Exit code 0, no errors

## Concepts
- PDF text extraction
- pdfplumber
- SSH remote execution
- financial statement parsing

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Jan-2026.pdf`

_Importance: 5 · Confidence: 1_
