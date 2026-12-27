---
type: file_edit
title: Added PayPal PDF cross-referencing section to personal-finance-csv-analysis skill
description: skill_manage patch inserted a new section before Pitfalls in SKILL.md
resource: agentmemory://observation/obs_mtcn777g_0d2534f6fcdf
tags: ["PayPal PDF statement extraction", "bank CSV amount matching", "merchant name normalization", "skill documentation", "file_edit"]
timestamp: 2026-08-28T07:40:59.061021+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

Patched SKILL.md in the personal-finance-csv-analysis skill to add a section on extracting merchant details from PayPal PDF statements and cross-referencing them against bank CSV rows. The new guidance specifies pdfplumber row extraction, first-detail-line merchant capture, amount-based matching with nearest-date tie-break, and relabeling generic bank descriptions with merchant names and categories.

## Facts
- Skill name: personal-finance-csv-analysis
- Action: patch via skill_manage tool
- New section: Cross-referencing external statements (e.g. PayPal PDFs)
- PayPal PDF header regex: ^(\d{2}/\d{2}/\d{4})\s+(.+?)\s+USD\s+(-?\d+\.\d{2})\s+(\d+\.\d{2})\s+(-?\d+\.\d{2})\s*$
- Merchant name is captured from the FIRST detail line after the header; stops on bank/footnote noise
- Bank matching uses rounded amount (±$0.01) with nearest-unused-date tie-break, not date matching
- PayPal authorization date vs USAA posting date differs by 0–4 days (avg ~1.6 days)
- Added pitfalls about PDF footnote bleed and cross-source amount matching

## Concepts
- PayPal PDF statement extraction
- bank CSV amount matching
- merchant name normalization
- skill documentation

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
