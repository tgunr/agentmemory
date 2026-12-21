---
type: CommandRun
title: List USAA finance files on remote host pro.local
description: SSH find of ~/Documents/Finance/USAA at maxdepth 3
resource: agentmemory://observation/obs_mtbgpo4p_edb7718dddd9
tags: ["SSH remote file listing", "personal finance data pipeline", "raw/processed/exports directory layout", "CSV data processing", "commandrun"]
timestamp: 2026-08-27T11:51:37.297716+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent enumerated the USAA personal finance project tree on remote machine pro.local over SSH. The layout reveals a two-stage pipeline: raw bank CSV downloads (bk_download.csv, bk_download_cc.csv) combined into processed/usaa_combined.csv by process.py, with analyze.py producing exports CSV/TXT reports and charts.png.

## Facts
- Command: ssh pro.local 'find ~/Documents/Finance/USAA -maxdepth 3 -type f | sort' (exit code 0)
- Remote user home is /Users/davec
- analysis/ contains analyze.py, process.py, charts.png
- exports/ contains income_spending.csv, monthly_cashflow.csv, summary.txt, uncategorized_review.csv
- processed/ contains usaa_combined.csv
- raw/ contains bk_download.csv and bk_download_cc.csv (bank download CSVs)
- Directory structure follows raw → processed → exports/analysis pipeline layout

## Concepts
- SSH remote file listing
- personal finance data pipeline
- raw/processed/exports directory layout
- CSV data processing

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/analyze.py`
- `/Users/davec/Documents/Finance/USAA/analysis/charts.png`
- `/Users/davec/Documents/Finance/USAA/analysis/process.py`
- `/Users/davec/Documents/Finance/USAA/exports/income_spending.csv`
- `/Users/davec/Documents/Finance/USAA/exports/monthly_cashflow.csv`
- `/Users/davec/Documents/Finance/USAA/exports/summary.txt`
- `/Users/davec/Documents/Finance/USAA/exports/uncategorized_review.csv`
- `/Users/davec/Documents/Finance/USAA/processed/usaa_combined.csv`
- `/Users/davec/Documents/Finance/USAA/raw/bk_download_cc.csv`
- `/Users/davec/Documents/Finance/USAA/raw/bk_download.csv`

_Importance: 3 · Confidence: 1_
