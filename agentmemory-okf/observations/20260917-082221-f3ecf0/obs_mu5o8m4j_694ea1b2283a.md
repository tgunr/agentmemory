---
type: CommandRun
title: Ran extract_james_west.py to parse message database
description: Executed python3 extract_james_west.py in /tmp with 180s timeout
resource: agentmemory://observation/obs_mu5o8m4j_694ea1b2283a
tags: ["iMessage attributedBody parsing", "message database extraction", "extract_james_west.py", "commandrun"]
timestamp: 2026-09-17T15:15:23.775931+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Ran the extract_james_west.py script against a message database, likely iMessage data given the attributedBody field. Of 377 total rows, 167 had plain text and 209 were recovered from attributedBody, leaving only one row (30054) with no extractable content. The extraction completed successfully with exit code 0.

## Facts
- Total rows processed: 377
- Messages with text: 167
- Messages needing parsing: 210
- Messages with attributedBody: 209
- Messages successfully extracted from attributedBody: 209
- One unparseable row: Row 30054 (2026-04-14 07:47:06) with no text and no attributedBody
- Exit code: 0, no errors

## Concepts
- iMessage attributedBody parsing
- message database extraction
- extract_james_west.py

## Files
- `/tmp/extract_james_west.py`

_Importance: 5 · Confidence: 1_
