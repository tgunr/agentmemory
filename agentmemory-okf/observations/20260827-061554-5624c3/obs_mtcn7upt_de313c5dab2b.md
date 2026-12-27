---
type: file_write
title: PayPal PDF to USAA bank CSV cross-reference notes
description: Condensed task-ready reference written to the personal-finance-csv-analysis skill
resource: agentmemory://observation/obs_mtcn7upt_de313c5dab2b
tags: ["PayPal PDF statement parsing", "regex extraction of transaction lines", "CSV cross-referencing between PayPal and USAA bank data", "merchant categorization", "transaction matching with date tolerance", "file_write"]
timestamp: 2026-08-28T07:41:29.532674+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 6
confidence: 1
---
# Summary

A working session on reconciling PayPal PDF statements against USAA checking transactions was distilled into a reusable reference file for the personal-finance-csv-analysis skill. The notes capture the PDF shape, the fragile header regex, merchant extraction and footnote-filtering rules, date-tolerant amount matching, and the downstream CSV outputs. This matters because naive parsing picks up footer paragraphs as transactions and naive matching ignores the 0-4 day posting lag.

## Facts
- PayPal statements export is a ZIP containing one PDF per month (e.g. statement-Jan-2026.pdf), each with monthly transaction headers and detail lines.
- Transaction header line format: 01/01/2026 PreApproved Payment Bill User Payment: Google LLC USD -17.91 0.00 -17.91, followed by detail lines including merchant name, USAA FEDERAL SAVINGS BANK -, Checking x-5479 17.91, USD, and ID: ...
- Footer/footnote paragraphs appear between transactions and mimic transaction lines to naive regexes, so they must be filtered out.
- Extraction regex used: ^(\d{2}/\d{2}/\d{4})\s+(.+?)\s+USD\s+(-?\d+\.\d{2})\s+(\d+\.\d{2})\s+(-?\d+\.\d{2})\s*$
- Merchant capture takes the FIRST non-ignored detail line; the loop breaks on a blank line, a next transaction header (^\d{2}/\d{2}/\d{4}\s+), or lines starting with USAA FEDERAL SAVINGS BANK, Checking, USD, ID:, PayPal Balance, Page, Contact us, ACCOUNT ACTIVITY, PAYPAL ACCOUNT, ACCOUNT STATEMENTS, Statement Period, This document, Transactions paid, In case of errors, bullet/number list markers, Tell us, We will, If we, no later than, the amount you think, so that you will, We must hear.
- Rows are dropped when the description contains For each transaction, In case of errors, error so that you will, We must hear from you, so that you will have the use, or the amount you think is in.
- Matching: PayPal authorizes on its date while USAA posts 0-4 days later (observed avg 1.6, max 4); match key is round(abs(amount), 2) within $0.01, tie-break by nearest unused USAA date, tracking used bank rows via id(row) so each bank row maps once.
- A PayPal User Initiated Withdrawal (transfer to bank) will not match a bank purchase row, which is expected.
- Merchant-to-category seed map includes Google LLC and Atlassian to Shopping, Peacock TV and DreamHost to Bills and Utilities, ETSY and GoDaddy and Microsoft and Cloudflare and Zeely and Creality 3D and Paddle to Shopping, HelloFresh to Groceries, Scrolller and Segpay and multiplex to Entertainment, Innodiets to Health and Wellness.
- Outputs produced: exports/paypal_transactions.csv, exports/usaa_paypal_crossref.csv (matched and unmatched), exports/paypal_merchant_map.csv (date, amount, old desc, real merchant), and processed/usaa_combined_enriched.csv (bank rows relabeled with refined_category).

## Concepts
- PayPal PDF statement parsing
- regex extraction of transaction lines
- CSV cross-referencing between PayPal and USAA bank data
- merchant categorization
- transaction matching with date tolerance

## Files
- `/Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis/references/paypal-pdf-crossref.md`
- `references/paypal-pdf-crossref.md`
- `exports/paypal_transactions.csv`
- `exports/usaa_paypal_crossref.csv`
- `exports/paypal_merchant_map.csv`
- `processed/usaa_combined_enriched.csv`

_Importance: 6 · Confidence: 1_
