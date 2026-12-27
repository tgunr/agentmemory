---
type: file_edit
title: Merchant extraction logic patched in PayPal/statement crossref parser
description: Edit to /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
resource: agentmemory://observation/obs_mtcmsxrj_ba04f607302f
tags: ["PDF statement parsing", "merchant extraction", "USAA / PayPal transaction cross-reference", "regex date header detection", "Python loop and startswith tuple filtering", "file_edit"]
timestamp: 2026-08-28T07:29:53.643142+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 4
confidence: 1
---
# Summary

The parser was capturing the wrong "merchant" value because it overwrote the candidate on every non-ignored line. The patch stops scanning at bank/footnote noise and keeps only the first detail line after each transaction header, improving merchant extraction for USAA/PayPal statement PDFs.

## Facts
- File modified: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py, patch mode "replace" applied successfully.
- Old behavior: the while loop assigned merchant = next_line whenever the line was not in the ignore-prefix tuple, overwriting any previously captured merchant.
- New behavior: computes _is_ignored (empty line or startswith one of the ignore prefixes); if ignored, break out of the loop; otherwise set merchant only if merchant is still empty, so the first detail line after the transaction header becomes the merchant.
- Extended the ignore-prefix list with four new strings: "no later than", "the amount you think", "so that you will", "We must hear".
- Loop still breaks when re.match(r"^\d{2}/\d{2}/\d{4}\s+", next_line) matches, i.e. a new transaction header.
- Lint status: ok (no output).

## Concepts
- PDF statement parsing
- merchant extraction
- USAA / PayPal transaction cross-reference
- regex date header detection
- Python loop and startswith tuple filtering

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 4 · Confidence: 1_
