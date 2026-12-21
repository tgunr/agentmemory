---
type: CommandRun
title: Query macOS Messages database for specific contacts
description: sqlite3 SELECT on chat.db joining message and handle tables
resource: agentmemory://observation/obs_mu5ndxor_8a4b09414763
tags: ["SQLite query", "macOS Messages database", "chat.db", "Absolute time conversion", "commandrun"]
timestamp: 2026-09-17T14:51:32.423358+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A terminal command executed sqlite3 against the local macOS Messages database to extract message metadata for four specific conversation handles. The query joined message and handle tables, converted macOS epoch timestamps to local datetime, and returned rows with empty text bodies, service types (RCS/SMS), and direction flags across several months in 2026. The result set was truncated in the observation output.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Query targeted handle ROWIDs: 1989, 1996, 1501, 1388
- Services observed: RCS and SMS
- is_from_me values: 0 (received) and 1 (sent)
- All message text fields returned empty/null
- Timestamps converted from macOS absolute time using offset 978307200
- Output spanned January through May 2026 and was truncated

## Concepts
- SQLite query
- macOS Messages database
- chat.db
- Absolute time conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
