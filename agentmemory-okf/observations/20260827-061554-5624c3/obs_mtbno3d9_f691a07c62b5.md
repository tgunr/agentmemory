---
type: file_edit
title: README updated with PayPal cross-reference project structure and outputs
description: USAA finance README reflects new PayPal PDF extraction pipeline
resource: agentmemory://observation/obs_mtbno3d9_f691a07c62b5
tags: ["PayPal cross-reference", "USAA finance tracking", "PDF statement extraction", "file_edit"]
timestamp: 2026-08-27T15:06:21.066569+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

README.md was patched to document the new PayPal cross-reference pipeline. The project structure now reflects the paypal-2026 statement PDFs, paypal_crossref.py script, and resulting CSV/Markdown exports. A new PayPal Cross Reference section summarizes 47 extracted transactions with a 47/47 match rate against USAA checking charges.

## Facts
- File modified: /Users/davec/Documents/Finance/USAA/README.md
- Project structure now includes raw/paypal-2026/statement-*.pdf directory
- Added analysis/paypal_crossref.py and analysis/usaa_paypal_crossref.md
- Added exports/paypal_transactions.csv and exports/usaa_paypal_crossref.csv
- PayPal Cross Reference section: 47 transactions extracted from Jan-Jul 2026 PDFs, 47/47 matched to USAA checking charges by amount
- PayPal authorizes first; USAA posts 0-4 days later (avg 1.6 days)
- Refresh instructions changed to: drop new USAA CSVs and PayPal PDFs into raw/ and re-run python3 refresh.py

## Concepts
- PayPal cross-reference
- USAA finance tracking
- PDF statement extraction

## Files
- `/Users/davec/Documents/Finance/USAA/README.md`

_Importance: 5 · Confidence: 1_
