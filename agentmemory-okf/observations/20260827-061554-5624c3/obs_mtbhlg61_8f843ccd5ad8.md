---
type: CommandRun
title: SSH query of USAA January 2026 transactions on pro.local
description: Remote CSV read via Python DictReader filtering by date prefix
resource: agentmemory://observation/obs_mtbhlg61_8f843ccd5ad8
tags: ["SSH remote execution", "CSV DictReader", "personal finance transaction query", "commandrun"]
timestamp: 2026-08-27T12:16:19.987083+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Executed a remote Python one-liner over SSH on pro.local to inspect the first 20 January 2026 transactions from a combined USAA finance CSV. The script used csv.DictReader to parse the file, filtered by date prefix, and printed date, account, description, and amount. The output shows a mix of checking and credit_card accounts with debits, credits, deposits, and Zelle transfers.

## Facts
- Connected to pro.local via SSH and ran an inline Python script
- Read ~/Documents/Finance/USAA/processed/usaa_combined.csv using csv.DictReader with utf-8 encoding
- Filtered rows where date starts with "2026-01" and limited output to first 20 rows
- Printed date, account, description, and amount fields for each matching transaction
- Sample transactions include Acorns (-10.0), Apple Credit Card (-1302.85), M&T Mortgage (-2142.15), Los Pericos Mexican Resta (65.0), Mobile Deposit (1234.0), and multiple Zelle transfers
- Command completed with exit code 0 and no error output

## Concepts
- SSH remote execution
- CSV DictReader
- personal finance transaction query

## Files
- `~/Documents/Finance/USAA/processed/usaa_combined.csv`

_Importance: 3 · Confidence: 1_
