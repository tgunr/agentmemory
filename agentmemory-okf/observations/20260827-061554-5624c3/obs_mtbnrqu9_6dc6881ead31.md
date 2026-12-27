---
type: CommandRun
title: Extracted USAA PayPal statement transactions via SSH
description: pdfplumber scan of Mar/Jun 2026 PayPal PDFs on pro.local
resource: agentmemory://observation/obs_mtbnrqu9_6dc6881ead31
tags: ["pdfplumber", "PDF text extraction", "USAA statement parsing", "PayPal transactions", "SSH remote execution", "commandrun"]
timestamp: 2026-08-27T15:09:11.454604+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

The command scanned USAA PayPal statement PDFs for matching date-prefixed lines and printed each transaction with surrounding lines. The extracted records show four outflows across two statement months, including two separate 06/23/2026 payments. This provides source data for reconciling PayPal charges to the USAA account.

## Facts
- SSH command to pro.local exited 0 and used python3 with pdfplumber to extract text from statement-Mar-2026.pdf and statement-Jun-2026.pdf under ~/Documents/Finance/USAA/raw/paypal-2026.
- 03/23/2026 PreApproved Payment Bill User Payment USD -94.95 to BillOReilly.com on USAA checking x-5479; transaction ID 4K285705S7643564A.
- 06/23/2026 PreApproved Payment Bill User Payment USD -88.00 to Innodiets on USAA checking x-5479; transaction ID 26P07578C3286505P.
- A separate 06/23/2026 PreApproved Payment Bill User Payment USD -10.44 to Segpay.com on USAA checking x-5479; transaction ID 0VM57387V98037041.
- 06/28/2026 Express Checkout Payment Paddle.com USD -63.87, followed by Market Limited, on USAA checking x-5479; transaction ID 9CG65357U0848071R.

## Concepts
- pdfplumber
- PDF text extraction
- USAA statement parsing
- PayPal transactions
- SSH remote execution

## Files
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Mar-2026.pdf`
- `~/Documents/Finance/USAA/raw/paypal-2026/statement-Jun-2026.pdf`

_Importance: 5 · Confidence: 1_
