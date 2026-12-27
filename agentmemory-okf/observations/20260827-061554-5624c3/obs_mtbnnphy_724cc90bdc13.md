---
type: FileRead
title: USAA finance project README structure and cash flow summary
description: ~/Documents/Finance/USAA/README.md lines 18-67
resource: agentmemory://observation/obs_mtbnnphy_724cc90bdc13
tags: ["personal finance", "CSV processing", "cash flow analysis", "fileread"]
timestamp: 2026-08-27T15:06:03.092320+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

Read the USAA personal finance project README showing directory layout, monthly cash flow for Jan-Aug 2026, aggregate income/spending, and 78 uncategorized transactions awaiting review. The project processes USAA bank/CC CSV exports through Python scripts into analysis and export artifacts.

## Facts
- Project located at ~/Documents/Finance/USAA with raw/, processed/, analysis/, exports/ directories
- Raw inputs: bk_download.csv, bk_download_cc.csv; processed output: usaa_combined.csv
- Analysis scripts: process.py, analyze.py, ai_categorize.py; exports include summary.txt, income_spending.csv, monthly_cashflow.csv, uncategorized_review.csv, ai_categorization.csv
- Monthly cash flow Jan-Aug 2026: net varies from -$2,392.47 (May) to $6,246.16 (Jan)
- Total income $84,035.81, total spending $80,233.25 across Jan-Aug 2026
- 78 uncategorized transactions need review in exports/uncategorized_review.csv
- AI categorization via analysis/ai_categorize.py outputs exports/ai_categorization.csv and analysis/ai_categorization.md

## Concepts
- personal finance
- CSV processing
- cash flow analysis

## Files
- `/Users/davec/Documents/Finance/USAA/README.md`

_Importance: 3 · Confidence: 1_
