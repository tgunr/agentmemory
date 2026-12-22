---
type: FileRead
title: Reviewed Texas landlord-tenant message extraction script
description: Skill view for texas-landlord-tenant loaded scripts/extract_messages.py
resource: agentmemory://observation/obs_mu5hzudn_ec3a0e30a969
tags: ["Apple Messages database", "SQLite query", "Apple epoch conversion", "Markdown evidence export", "fileread"]
timestamp: 2026-09-17T12:20:36.872628+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

The skill view exposed a Python utility for extracting Apple Messages for court evidence. It encodes case-specific database, output, cutoff, handle, and chat settings in the script, so those values must be adjusted for other cases.

## Facts
- Python script exports Apple Messages from a local SQLite chat database to a Markdown file for court evidence.
- Default database path is /Users/davec/Library/Messages/chat.db; default output is /Users/davec/Downloads/james_west_messages.md.
- Configuration includes CUTOFF = 2026-03-14, so messages after that date only; HANDLES = [1989, 1996, 1501]; and CHATS = [1921, 2052, 2054].
- Comments identify the three handle IDs as RCS, SMS, and email.
- The SQL joins message, chat_handle_join, handle, and chat tables, filters by date and handle or chat IDs, and orders messages oldest first.
- Apple message dates are nanoseconds since 2001-01-01; the script converts them with EPOCH_2001 = 978307200 and outputs UTC timestamps.
- Output is a Markdown list with timestamp, handle ID, chat identifier, and newline-normalized message text; it prints the exported message count.

## Concepts
- Apple Messages database
- SQLite query
- Apple epoch conversion
- Markdown evidence export

## Files
- `scripts/extract_messages.py`
- `/Users/davec/.hermes/skills/texas-landlord-tenant/scripts/extract_messages.py`

_Importance: 3 · Confidence: 1_
