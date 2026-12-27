---
type: file_edit
title: Replace {msg_num} format placeholder with literal MSG_NUM_PLACEHOLDER
description: build_court_document.py court document header
resource: agentmemory://observation/obs_mu5piii8_e3a480c90156
tags: ["string formatting placeholder", "court document generation", "file_edit"]
timestamp: 2026-09-17T15:51:05.261944+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A patch replaced the Python-style {msg_num} placeholder with a literal MSG_NUM_PLACEHOLDER token in the court document header's Total Messages field, likely to avoid premature string formatting or to allow later substitution.

## Facts
- File: /tmp/build_court_document.py (resolved /private/tmp/build_court_document.py)
- Changed "{msg_num}" to "MSG_NUM_PLACEHOLDER" in the "Total Messages" header line
- Surrounding context: Exported September 17, 2026; Source macOS Messages database; Date Range March 14 – September 17, 2026
- Patch applied successfully; lint ok

## Concepts
- string formatting placeholder
- court document generation

## Files
- `/tmp/build_court_document.py`

_Importance: 4 · Confidence: 1_
