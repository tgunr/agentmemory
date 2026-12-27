---
type: CommandRun
title: Queried Hermes sessions database for project/gateway/profile sessions
description: sqlite3 read on /Users/davec/.hermes/state.db
resource: agentmemory://observation/obs_mun3xs3j_5abda46e98fe
tags: ["sqlite3", "Hermes state database", "session management", "commandrun"]
timestamp: 2026-09-29T20:06:57.134154+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A read-only sqlite3 query was executed against the Hermes state database to retrieve recent sessions whose titles contain keywords related to projects, gateways, profiles, or bottom bar. The results show 50 sessions (output truncated), all in the "default" profile, spanning from July to September 2026. This provides insight into recent session activity and topic focus within the Hermes system.

## Facts
- Command: sqlite3 /Users/davec/.hermes/state.db with SELECT on sessions table
- Filters: title LIKE %bottom%, %project%, %gateway%, or %profile%
- Columns returned: id, profile_name, title, started_at (converted from unixepoch), message_count
- Ordering: started_at DESC, LIMIT 50
- Most recent session: id=20260929_150528_e8d109, title="Add projects to bottom bar", started 2026-09-29 20:05:29, 24 messages
- All returned rows have profile_name "default"
- Output was truncated at row ~43 ("Love S...")

## Concepts
- sqlite3
- Hermes state database
- session management

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
