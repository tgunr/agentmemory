---
type: file_write
title: Create USAA PayPal enrichment script
description: Script to merge matched PayPal merchant names and categories into USAA bank transactions
resource: agentmemory://observation/obs_mtcmtvft_6040c03781f1
tags: ["Python CSV processing", "PayPal statement reconciliation", "USAA bank data enrichment", "merchant categorization", "data pipeline", "file_write"]
timestamp: 2026-08-28T07:30:37.283508+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python utility was created to enrich USAA bank records by matching them to PayPal statement entries and replacing generic descriptions with real merchant names and categories. It reads cross-reference and combined CSV inputs, then writes enriched bank data and a merchant mapping export; lint passed and the file was verified.

## Facts
- Created /Users/davec/Documents/Finance/USAA/analysis/enrich_paypal.py, 5,472 bytes, with dirs_created true, verified true, and lint status ok.
- The Python 3 script reads exports/usaa_paypal_crossref.csv for matched pairs and processed/usaa_combined.csv for full bank data.
- It writes processed/usaa_combined_enriched.csv with paypal_merchant and refined_category where applicable, plus exports/paypal_merchant_map.csv containing date, amount, usaa_old_desc, and paypal_merchant.
- Processing only includes rows with match_status equal to matched and a non-empty paypal_description; the merge key is (usaa_date, stripped usaa_amount).
- clean_merchant parses PayPal descriptions by splitting on ' - ', strips footnote phrases such as no later than, We must hear, and so that you will, then falls back to text after a colon if needed.
- categorize lowercases and strips merchant names, uses an exact MERCHANT_CATEGORY lookup, then substring matching, defaulting to Shopping for unmapped merchants.
- MERCHANT_CATEGORY includes mappings such as google llc, atlassian us inc., etsy inc, godaddy.com llc, microsoft corporation, billoReilly.com, bright market llc dba fastspring, creality 3d - (hk) technology limited, cloudflare inc, uab kilo grupė, zeely inc., axosoft llc, and paddle.com market limited to Shopping.
- Other mappings include peacock tv and dreamhost llc to Bills & Utilities, paypal inc. to Financial, hellofresh to Groceries, graphiqly, scrolller inc., segpay.com, and multiplex to Entertainment, and innodiets to Health & Wellness.
- BASE is set to the parent of the script directory, with PROCESSED and EXPORTS resolved under it and both directories created if missing.

## Concepts
- Python CSV processing
- PayPal statement reconciliation
- USAA bank data enrichment
- merchant categorization
- data pipeline

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/enrich_paypal.py`
- `exports/usaa_paypal_crossref.csv`
- `processed/usaa_combined.csv`
- `processed/usaa_combined_enriched.csv`
- `exports/paypal_merchant_map.csv`

_Importance: 5 · Confidence: 1_
