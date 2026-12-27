---
type: FileRead
title: Read court document builder script generating HTML evidence report
description: Lines 241+ of /tmp/build_court_document.py showing HTML templates and transcript parsing logic
resource: agentmemory://observation/obs_mu5qvfzw_233b9a491c9c
tags: ["HTML document generation", "transcript parsing", "court evidence report", "message formatting with timestamps", "fileread"]
timestamp: 2026-09-17T16:29:08.153325+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Read portion of /tmp/build_court_document.py showing HTML generation for a legal evidence document. The script parses a message transcript, formats it with numbered messages and timestamps, and assembles sections including financial damages calculations. This matters because it defines how court evidence is structured and rendered from raw message data.

## Facts
- Script builds HTML court document with sections: Table of Contents, Relationship Deterioration Narrative, Chronological Transcript, Evidence Summary by Topic, Financial Summary
- Transcript parser skips headers, tapbacks, attachments, and URLs; formats messages with line numbers and timestamps
- Message legend: L = Landlord, T = Tenant; messages sourced from Messages database
- Financial summary includes rent arrears ($400/month), electricity shortfall ($854 for 14 bills), and late fee ($18 per Texas Prop. Code §92.019)
- References /Users/davec/Library/Messages/Attachments/ path for message attachments
- Page breaks inserted every ~40 messages using page_estimate counter

## Concepts
- HTML document generation
- transcript parsing
- court evidence report
- message formatting with timestamps

## Files
- `/tmp/build_court_document.py`

_Importance: 5 · Confidence: 1_
