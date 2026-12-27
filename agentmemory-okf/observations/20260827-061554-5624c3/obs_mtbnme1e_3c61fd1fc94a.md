---
type: CommandRun
title: Validate cleaned PayPal CSV and matched date gaps
description: Remote check on pro.local finance exports
resource: agentmemory://observation/obs_mtbnme1e_3c61fd1fc94a
tags: ["finance reconciliation", "CSV validation", "date matching", "commandrun"]
timestamp: 2026-08-27T15:05:01.582793+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

Checked the exported PayPal transaction CSV for leftover footnote text and found none. Also analyzed matched USAA/PayPal cross-reference pairs, finding date differences between 0 and 4 days with an average of 1.6 days.

## Facts
- PayPal CSV contains 47 total rows
- 0 rows contain leftover footnote-like descriptions
- Cross-reference CSV contains matched pairs with day gaps ranging from 0 to 4 days
- Average matched day gap is 1.6 days

## Concepts
- finance reconciliation
- CSV validation
- date matching

## Files
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`
- `~/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`

_Importance: 4 · Confidence: 1_
