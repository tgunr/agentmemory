---
type: FileRead
title: Read iMessage extraction script /tmp/extract_james_west.py
description: Python script reading chat.db to recover empty-text messages via attributedBody
resource: agentmemory://observation/obs_mu5o7xx4_1c2869adb618
tags: ["iMessage chat.db extraction", "attributedBody blob parsing", "Apple epoch timestamp conversion", "SQLite message table query", "fileread"]
timestamp: 2026-09-17T15:14:52.403910+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Read a Python extraction script designed to recover iMessage text from chat.db rows where the text column is empty, by parsing the attributedBody blob through multiple fallback strategies. The script filters messages from specific handle IDs associated with James West after March 14, 2026, converting Apple epoch nanoseconds to human-readable dates.

## Facts
- Script targets /Users/davec/Library/Messages/chat.db and writes to /Users/davec/Downloads/Eviction
- Filters handle IDs 1989, 1996, 1501, 1388 (James West) with Apple epoch date >= March 14, 2026
- Converts Apple nanosecond timestamps (2001-01-01 epoch, offset 978307200s) to local datetime strings
- try_extract_attributedBody() attempts UTF-16-LE, UTF-8, ASCII pattern, and plist parsing strategies on the blob
- Query selects ROWID, date, text, attributedBody, handle, service, is_from_me, handle_id from message joined with handle

## Concepts
- iMessage chat.db extraction
- attributedBody blob parsing
- Apple epoch timestamp conversion
- SQLite message table query

## Files
- `/tmp/extract_james_west.py`

_Importance: 4 · Confidence: 1_
