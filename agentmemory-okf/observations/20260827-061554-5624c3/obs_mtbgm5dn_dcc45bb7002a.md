---
type: file_write
title: Create USAA transaction processing script
description: Implementation of ETL pipeline for USAA CSV exports
resource: agentmemory://observation/obs_mtbgm5dn_dcc45bb7002a
tags: ["ETL pipeline", "Data normalization", "CSV processing", "Financial data parsing", "file_write"]
timestamp: 2026-08-27T11:48:53.043362+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

Created a Python ETL script to consolidate raw USAA bank and credit card CSV exports into a single, cleaned dataset. The script handles data normalization, currency parsing, and generates a summary report for audit purposes.

## Facts
- Script processes 'bk_download.csv' (checking) and 'bk_download_cc.csv' (credit card).
- Normalizes categories to Title Case and handles 'Uncategorized' defaults.
- Parses currency strings by removing '$' and ',' symbols.
- Outputs a combined dataset to 'processed/usaa_combined.csv'.
- Generates a summary report in 'exports/summary.txt'.
- Standardizes transaction status to 'Posted' or 'Pending'.

## Concepts
- ETL pipeline
- Data normalization
- CSV processing
- Financial data parsing

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/process.py`

_Importance: 6 · Confidence: 1_
