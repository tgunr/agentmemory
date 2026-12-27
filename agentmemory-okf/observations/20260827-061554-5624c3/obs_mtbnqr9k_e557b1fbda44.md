---
type: CommandRun
title: Extracted PayPal statement transaction for 03/05/2026
description: PayPal March 2026 statement, transaction to Atlassian US, Inc.
resource: agentmemory://observation/obs_mtbnqr9k_e557b1fbda44
tags: ["PDF extraction", "finance statement parsing", "commandrun"]
timestamp: 2026-08-27T15:08:25.349543+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Ran a Python/pdfplumber script on the PayPal March 2026 statement to locate the 03/05/2026 transaction. Found a PreApproved Payment Bill User Payment of -42.40 USD to Atlassian US, Inc., with resulting balance -42.40.

## Facts
- Statement file: ~/Documents/Finance/USAA/raw/paypal-2026/statement-Mar-2026.pdf on pro.local
- Transaction date 03/05/2026: PreApproved Payment Bill, User Payment, USD -42.40, running balance 0.00 to -42.40
- Payee: Atlassian US, Inc.

## Concepts
- PDF extraction
- finance statement parsing

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Mar-2026.pdf`

_Importance: 3 · Confidence: 1_
