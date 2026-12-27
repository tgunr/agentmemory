---
type: CommandRun
title: SSH query identifies unmatched PayPal withdrawal on pro.local
description: Ran Python CSV cross-reference script via SSH on remote host
resource: agentmemory://observation/obs_mtcmuso4_d57257fa8484
tags: ["PayPal-USANA reconciliation", "CSV cross-reference", "duplicate_bank_match", "unmatched_paypal", "commandrun"]
timestamp: 2026-08-28T07:31:20.350284+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A Python one-liner was run over SSH on pro.local to inspect two USAA/PayPal export CSVs. It found a single unmatched PayPal transaction dated 2026-05-20: a -50.00 User Initiated Withdrawal flagged as duplicate_bank_match. The companion check for "USAA FEDERAL" descriptions in paypal_transactions.csv returned no results, indicating no reciprocal rows were found there.

## Facts
- Command executed over SSH on pro.local with a 120s timeout; exit code 0, no error
- usaa_paypal_crossref.csv has one unmatched_paypal row: 2026-05-20, "User Initiated Withdrawal", -50.00, reason duplicate_bank_match
- paypal_transactions.csv contains no rows with "USAA FEDERAL" in the description field
- Both CSV files are located at ~/Documents/Finance/USAA/exports/ on the remote host

## Concepts
- PayPal-USANA reconciliation
- CSV cross-reference
- duplicate_bank_match
- unmatched_paypal

## Files
- `~/Documents/Finance/USAA/exports/usaa_paypal_crossref.csv`
- `~/Documents/Finance/USAA/exports/paypal_transactions.csv`

_Importance: 5 · Confidence: 1_
