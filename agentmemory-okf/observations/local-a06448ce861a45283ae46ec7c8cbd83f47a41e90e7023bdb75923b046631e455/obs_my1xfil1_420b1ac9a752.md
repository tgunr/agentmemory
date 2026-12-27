---
type: file_write
title: Wrote mail-parsing script parse_mail.py
description: Scratch utility to parse cached mail_*.txt into recent-messages report
resource: agentmemory://observation/obs_my1xfil1_420b1ac9a752
tags: ["mail parsing", "box-drawing table parsing", "timezone conversion", "file_write"]
timestamp: 2026-12-24T19:00:26.965083+00:00
source: agentmemory
session_id: local-a06448ce861a45283ae46ec7c8cbd83f47a41e90e7023bdb75923b046631e455
importance: 3
confidence: 1
---
# Summary

A new scratch script was created to parse cached mail export files into a deduplicated, time-filtered recent-messages listing. It normalizes per-account rows and converts timestamps to US Central local time for display.

## Facts
- Wrote /Users/davec/.hermes/cache/scratch/parse_mail.py (1385 bytes, verified, lint ok)
- Parses /Users/davec/.hermes/cache/scratch/mail_*.txt files, deriving account as "default" if filename contains "default" else "gmail"
- Splits rows on box-drawing separator ┆, requires 6+ cells, validates numeric message id and ISO timestamp with timezone offset
- Deduplicates by (account, message id) tuple
- Filters to messages on or after 2026-12-23 13:00 CST (UTC-6), sorts ascending, prints account, id, flags, local time, sender, subject

## Concepts
- mail parsing
- box-drawing table parsing
- timezone conversion

## Files
- `/Users/davec/.hermes/cache/scratch/parse_mail.py`

_Importance: 3 · Confidence: 1_
