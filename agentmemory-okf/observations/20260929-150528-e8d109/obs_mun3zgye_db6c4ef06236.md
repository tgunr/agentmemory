---
type: CommandRun
title: Query Hermes message history database
description: sqlite3 session message inspection for session 20260828_120911_c41db6
resource: agentmemory://observation/obs_mun3zgye_db6c4ef06236
tags: ["SQLite database", "message history", "session query", "Hermes state", "commandrun"]
timestamp: 2026-09-29T20:08:16.020409+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

Ran a sqlite3 query against the Hermes state database to inspect message history for a specific session. The query returned message IDs, roles, tool names, and content lengths, showing a mix of assistant, user, and tool messages with varying content sizes. Output was truncated after approximately 200 rows.

## Facts
- Command: sqlite3 /Users/davec/.hermes/state.db "SELECT id, role, tool_name, length(content) as content_len FROM messages WHERE session_id='20260828_120911_c41db6' ORDER BY timestamp ASC LIMIT 200;"
- Database path: /Users/davec/.hermes/state.db
- Session ID: 20260828_120911_c41db6
- Roles observed: assistant, user, tool
- Tool names observed: skill_view, terminal, computer_use
- Content lengths range from 33 bytes up to 4985+ bytes (output truncated)
- Some message IDs appear duplicated with identical content lengths

## Concepts
- SQLite database
- message history
- session query
- Hermes state

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
