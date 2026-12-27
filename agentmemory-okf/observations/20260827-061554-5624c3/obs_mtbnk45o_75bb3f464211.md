---
type: CommandRun
title: Reconcile PayPal vs USAA transactions via SSH
description: Ran Python on pro.local comparing CSV exports and processed USAA data
resource: agentmemory://observation/obs_mtbnk45o_75bb3f464211
tags: ["transaction reconciliation", "CSV parsing", "date+amount matching", "personal finance data", "SSH remote execution", "commandrun"]
timestamp: 2026-08-27T15:03:15.465994+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python script was run remotely on pro.local to compare PayPal transaction exports against USAA bank transactions filtered by "paypal" in the description. The goal was to reconcile the two sources by matching date and amount. Results show 51 PayPal rows and 85 USAA paypal-related rows, but only 1 matches on exact date+amount, indicating significant date posting delays between PayPal and USAA that require fuzzy date matching or amount-only matching instead.

## Facts
- Executed Python script via SSH on pro.local with 120s timeout, exit code 0
- PayPal CSV: ~/Documents/Finance/USAA/exports/paypal_transactions.csv, 51 rows
- USAA combined CSV: ~/Documents/Finance/USAA/processed/usaa_combined.csv, 85 rows mention "paypal" in description
- Date+amount matching found only 1 match out of 51 PayPal rows
- Sample shows date offset: PayPal 2026-01-01 amount -17.91 vs USAA 2026-01-05 amount -17.91
- USAA descriptions are generic ("PayPal Purchase", "PayPal Pay in 4") while PayPal has merchant details

## Concepts
- transaction reconciliation
- CSV parsing
- date+amount matching
- personal finance data
- SSH remote execution

## Files
- `/home/user/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `/home/user/Documents/Finance/USAA/processed/usaa_combined.csv`

_Importance: 5 · Confidence: 1_
