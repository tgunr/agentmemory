---
type: CommandRun
title: Read PayPal transaction export over SSH
description: Printed 47 data rows from remote CSV
resource: agentmemory://observation/obs_mtbnpr6c_db158ddb60e9
tags: ["CSV export", "PayPal transactions", "remote SSH command", "personal finance", "commandrun"]
timestamp: 2026-08-27T15:07:38.577422+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

The remote PayPal/USAA CSV export was read successfully and its rows printed. The data covers January through July 2026, with mostly debit transactions and one Creality refund.

## Facts
- Command ran over SSH to pro.local using Python csv.DictReader.
- Source file: ~/Documents/Finance/USAA/exports/paypal_transactions.csv.
- Columns printed: date, description, amount.
- Transactions span 2026-01-01 through 2026-07-28.
- 47 transaction rows were printed.
- One credit/refund appears: CREALITY 3D (HK), +50.00 on 2026-05-20.
- All other printed amounts are negative debits.
- Merchants include Google, Atlassian, Peacock TV, Etsy, GoDaddy, Microsoft, HelloFresh, Cloudflare, Zeely, and others.
- Some descriptions include trailing statement text.

## Concepts
- CSV export
- PayPal transactions
- remote SSH command
- personal finance

## Files
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`

_Importance: 4 · Confidence: 1_
