---
type: file_write
title: Create USAA transaction AI categorization script
description: Python script for categorizing uncategorized USAA transactions
resource: agentmemory://observation/obs_mtbgtuqj_c29b595ac2ca
tags: ["Python CSV transaction categorization", "keyword-based rule mapping", "USAA bank transactions", "pathlib and collections.defaultdict", "file_write"]
timestamp: 2026-08-27T11:54:52.501664+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

A Python script was created to assist categorization of uncategorized USAA transactions using keyword rules and CSV outputs. The file was written, verified, and lint-clean at the resolved project path.

## Facts
- Created /Users/davec/Documents/Finance/USAA/analysis/ai_categorize.py (8,165 bytes) with lint status ok and verification passed.
- The script reads processed/usaa_combined.csv and writes exports/ai_categorization.csv plus analysis/ai_categorization.md.
- It uses Python csv, pathlib, datetime, and collections.defaultdict.
- It defines CATEGORY_RULES mapping merchant keywords to categories including Investments, Transfer, Banking, Service Fee, Interest Income, Income, Shopping, Transportation, Travel, Bills & Utilities, Mortgage & Rent, Groceries, Restaurants, and Health & Wellness.

## Concepts
- Python CSV transaction categorization
- keyword-based rule mapping
- USAA bank transactions
- pathlib and collections.defaultdict

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/ai_categorize.py`

_Importance: 6 · Confidence: 1_
