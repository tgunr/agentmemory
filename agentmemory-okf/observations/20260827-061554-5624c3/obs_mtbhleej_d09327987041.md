---
type: CommandRun
title: SSH into pro.local to preview PayPal transactions CSV
description: Ran head -n 20 on remote paypal_transactions.csv via SSH
resource: agentmemory://observation/obs_mtbhleej_d09327987041
tags: ["SSH remote file access", "CSV financial data inspection", "PayPal transaction parsing", "commandrun"]
timestamp: 2026-08-27T12:16:17.682313+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

Used SSH to remotely read the first 20 lines of a PayPal transactions CSV stored on pro.local. The file contains financial transaction data with columns for date, description, amount, fees, total, and source PDF reference, covering Jan-Feb 2026. This appears to be part of a finance data inspection workflow.

## Facts
- Connected to pro.local via SSH
- File path: ~/Documents/Finance/USAA/exports/paypal_transactions.csv
- CSV columns: date, description, amount, fees, total, source_pdf
- Previewed 20 rows spanning January and February 2026
- Transactions are mostly negative amounts (outgoing PayPal payments)
- Source PDFs referenced: statement-Jan-2026.pdf and statement-Feb-2026.pdf
- Exit code 0, no errors

## Concepts
- SSH remote file access
- CSV financial data inspection
- PayPal transaction parsing

## Files
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`

_Importance: 4 · Confidence: 1_
