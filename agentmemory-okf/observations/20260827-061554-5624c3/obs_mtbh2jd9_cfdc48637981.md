---
type: file_write
title: Created Python USAA transaction categorizer
description: Script writes categorized USAA transaction outputs for review and export.
resource: agentmemory://observation/obs_mtbh2jd9_cfdc48637981
tags: ["USAA transaction categorization", "Python CSV data processing", "keyword-to-category rules", "financial transaction exports", "file_write"]
timestamp: 2026-08-27T12:01:37.612536+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Created a Python helper for categorizing uncategorized USAA transactions using keyword-based rules. The script reads a combined transaction CSV and writes categorized CSV and Markdown outputs for review and export. The write was verified and passed lint.

## Facts
- Wrote /Users/davec/Documents/Finance/USAA/analysis/ai_categorize.py, 8953 bytes, with verified true, lint status ok, and directories created.
- The Python 3 script is documented as AI-assisted categorization for uncategorized USAA transactions and imports csv, pathlib, datetime, and collections.defaultdict.
- It resolves the project root from the script location and uses processed/usaa_combined.csv as the combined input path under processed.
- Outputs are exports/ai_categorization.csv and analysis/ai_categorization.md under exports and analysis directories.
- It defines a CATEGORY_RULES dictionary mapping merchant keywords to categories including Investments, Transfer, Banking, Service Fee, Interest Income, Income, Shopping, Transportation, Travel, Bills & Utilities, Mortgage & Rent, Groceries, Restaurants, and Health & Wellness.

## Concepts
- USAA transaction categorization
- Python CSV data processing
- keyword-to-category rules
- financial transaction exports

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/ai_categorize.py`

_Importance: 5 · Confidence: 1_
