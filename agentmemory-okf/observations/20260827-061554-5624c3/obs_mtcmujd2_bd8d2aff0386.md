---
type: CommandRun
title: Checked PayPal transactions for footnote bleed and enriched merchant relabels
description: SSH to pro.local; validated paypal_transactions.csv and sampled usaa_combined_enriched.csv
resource: agentmemory://observation/obs_mtcmujd2_bd8d2aff0386
tags: ["CSV data validation", "PayPal transaction enrichment", "merchant relabeling / description normalization", "finance data cleaning", "footnote bleed detection", "commandrun"]
timestamp: 2026-08-28T07:31:08.289917+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

A Python data-quality check ran remotely on pro.local to verify that PayPal exports did not contain trailing footnote text, and to inspect how the enriched USAA combined file relabels raw PayPal merchant strings. The check found zero footnote rows and confirmed the relabeling pipeline is producing named merchants with categories.

## Facts
- Script scanned paypal_transactions.csv for footnote/billing-text bleed using keywords "no later than", "For each", "We must", "you will have", "the amount you think" and found 0 matching rows, so no footnote contamination was detected.
- Enriched file usaa_combined_enriched.csv maps generic PayPal descriptors to real merchants, e.g. "PAYPAL INST XFER **" became Google LLC (Shopping), Atlassian US, Inc. (Shopping), Peacock TV (Bills & Utilities), PayPal Inc. (Financial), ETSY INC (Shopping), GoDaddy.com, LLC (Shopping), Microsoft Corporation (Shopping).
- Non-PayPal-pattern rows also relabeled: "NO COMPANY IAT PAYPAL **" to "No Company" (Shopping) and "GRAPHIQLY IAT PAYPAL **" to "Graphiqly" (Entertainment).
- Sample of 10 enriched relabeled rows displayed with date, old description, new description, and refined_category; command exited 0.

## Concepts
- CSV data validation
- PayPal transaction enrichment
- merchant relabeling / description normalization
- finance data cleaning
- footnote bleed detection

## Files
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `~/Documents/Finance/USAA/processed/usaa_combined_enriched.csv`

_Importance: 2 · Confidence: 1_
