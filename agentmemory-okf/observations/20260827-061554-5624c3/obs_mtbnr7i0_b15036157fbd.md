---
type: CommandRun
title: Extract PayPal transactions 03/05 and 03/23 from USAA statement PDF via SSH
description: Remote script on pro.local parsed statement-Mar-2026.pdf with pdfplumber
resource: agentmemory://observation/obs_mtbnr7i0_b15036157fbd
tags: ["pdfplumber PDF text extraction", "PayPal statement transaction parsing", "SSH remote execution", "transaction amount and merchant matching", "commandrun"]
timestamp: 2026-08-27T15:08:46.390215+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent inspected a PayPal statement PDF on the remote host pro.local to identify transactions dated 03/05 and 03/23, pairing payment amounts with merchant descriptions. Both matches were found cleanly, giving -42.40 for Atlassian US, Inc. and -94.95 for BillOReilly.com.

## Facts
- Executed ssh pro.local running a python3 heredoc that uses pdfplumber to open ~/Documents/Finance/USAA/raw/paypal-2026/statement-Mar-2026.pdf and print lines starting with 03/05, 03/23, or following such lines
- Line 18: '03/05/2026 PreApproved Payment Bill User Payment: USD -42.40 0.00 -42.40' followed by line 19 'Atlassian US, Inc.'
- Line 38: '03/23/2026 PreApproved Payment Bill User Payment: USD -94.95 0.00 -94.95' followed by line 39 'BillOReilly.com'
- Command exited with code 0 and produced no error output

## Concepts
- pdfplumber PDF text extraction
- PayPal statement transaction parsing
- SSH remote execution
- transaction amount and merchant matching

## Files
- `Documents/Finance/USAA/raw/paypal-2026/statement-Mar-2026.pdf`

_Importance: 3 · Confidence: 1_
