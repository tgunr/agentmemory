---
type: FileRead
title: Read Apple Messages extraction script for Texas landlord-tenant case
description: Skill texas-landlord-tenant supplied scripts/extract_messages.py
resource: agentmemory://observation/obs_mu5j9sth_178a8253edf6
tags: ["Apple Messages database extraction", "Python sqlite3", "Apple epoch conversion", "court evidence export", "RCS SMS email filtering", "fileread"]
timestamp: 2026-09-17T12:56:21.016406+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

The skill provided a court-evidence message extraction script configured for a specific macOS Messages database and recipient/chat IDs. It is intended to export post-cutoff messages into a readable markdown file for the Texas landlord-tenant matter.

## Facts
- Python script extracts Apple Messages from /Users/davec/Library/Messages/chat.db by default and writes /Users/davec/Downloads/james_west_messages.md.
- It filters messages after CUTOFF = 2026-03-14 using HANDLES [1989, 1996, 1501] and CHATS [1921, 2052, 2054], covering RCS, SMS, and email.
- Converts Apple message dates stored as nanoseconds since 2001-01-01 using offset 978307200 seconds into UTC datetimes before formatting output.
- SQL joins message, chat_handle_join, handle, and chat tables, orders by message date ascending, and writes markdown lines with timestamp, handle ID, chat identifier, and single-line text.
- Key configuration constants DB_PATH, OUTPUT, CUTOFF, HANDLES, and CHATS are editable at the top of the script.

## Concepts
- Apple Messages database extraction
- Python sqlite3
- Apple epoch conversion
- court evidence export
- RCS SMS email filtering

## Files
- `scripts/extract_messages.py`
- `/Users/davec/.hermes/skills/texas-landlord-tenant/scripts/extract_messages.py`

_Importance: 3 · Confidence: 1_
