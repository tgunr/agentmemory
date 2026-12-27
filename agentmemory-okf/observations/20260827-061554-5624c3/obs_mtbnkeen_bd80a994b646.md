---
type: CommandRun
title: PayPal-USAA transaction reconciliation via SSH
description: Ran Python script on pro.local to match PayPal exports against USAA processed CSV
resource: agentmemory://observation/obs_mtbnkeen_bd80a994b646
tags: ["financial transaction reconciliation", "CSV data matching", "PayPal USAA integration", "対照処理", "commandrun"]
timestamp: 2026-08-27T15:03:28.748012+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python reconciliation script was run over SSH on pro.local to match PayPal transaction exports against USAA bank records using amount and nearest-date matching. 44 out of 51 PayPal transactions found corresponding USAA entries, indicating strong overlap but 7 unmatched transactions requiring further investigation.

## Facts
- SSH connected to pro.local and executed Python script
- Compared PayPal transactions (~/Documents/Finance/USAA/exports/paypal_transactions.csv) against USAA combined CSV (~/Documents/Finance/USAA/processed/usaa_combined.csv)
- Filter: only USAA rows containing "paypal" in description were considered
- Matching criteria: exact amount match within 0.01, nearest date by day difference
- Result: 44 of 51 PayPal transactions matched
- First 15 matched entries printed with date, description, amount, and status

## Concepts
- financial transaction reconciliation
- CSV data matching
- PayPal USAA integration
- 対照処理

## Files
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `~/Documents/Finance/USAA/processed/usaa_combined.csv`

_Importance: 5 · Confidence: 1_
