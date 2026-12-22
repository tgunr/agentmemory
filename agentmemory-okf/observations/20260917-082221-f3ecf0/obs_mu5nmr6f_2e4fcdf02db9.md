---
type: FileRead
title: Viewed texas-landlord-tenant skill: extract_messages.py content
description: skill_view returned full source of scripts/extract_messages.py
resource: agentmemory://observation/obs_mu5nmr6f_2e4fcdf02db9
tags: ["Apple Messages extraction", "SQLite database query", "Apple epoch conversion", "court evidence export", "fileread"]
timestamp: 2026-09-17T14:58:23.892999+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

The texas-landlord-tenant skill's extract_messages.py script was viewed in full. The script queries the local Apple Messages SQLite database, filters messages by a date cutoff and specific handle/chat ROWIDs, converts Apple nanosecond timestamps to UTC, and exports matching messages to a dated markdown file for legal evidence purposes.

## Facts
- Script extracts Apple Messages from /Users/davec/Library/Messages/chat.db for court evidence
- Output written to /Users/davec/Downloads/james_west_messages.md in markdown format
- Apple epoch: message.date is nanoseconds since 2001-01-01; EPOCH_2001 = 978307200 seconds
- Cutoff date filter: 2026-03-14 (messages after this date only)
- HANDLES configured: [1989, 1996, 1501] for RCS, SMS, email
- CHATS configured: [1921, 2052, 2054] primary chat ROWIDs
- SQL joins message, chat_handle_join, handle, and chat tables; results ordered by date ascending
- Script file path: scripts/extract_messages.py; source at /Users/davec/.hermes/skills/texas-landlord-tenant/scripts/extract_messages.py

## Concepts
- Apple Messages extraction
- SQLite database query
- Apple epoch conversion
- court evidence export

## Files
- `scripts/extract_messages.py`

_Importance: 3 · Confidence: 1_
