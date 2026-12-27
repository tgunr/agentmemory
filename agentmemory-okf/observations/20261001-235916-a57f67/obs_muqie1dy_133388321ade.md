---
type: CommandRun
title: Queried Hermes state.db for session and token stats
description: Ran two sqlite3 SELECT queries against ~/.hermes/state.db
resource: agentmemory://observation/obs_muqie1dy_133388321ade
tags: ["SQLite", "Hermes state.db", "token_count", "commandrun"]
timestamp: 2026-10-02T05:14:48.836276+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes SQLite state database to understand session/message volume and whether token_count is populated. The token_count column appears to be entirely NULL across all messages, indicating token counting may not be implemented or recorded yet.

## Facts
- Database path: ~/.hermes/state.db
- First query joined sessions s with messages m, grouped by session, ordered by max token_count DESC, LIMIT 8
- Returned 8 sessions; titles include "Git: Show Git Repositories in Folder View", "Missing /shell command after rebuild", "Calculate shellac pound cut mixture", "Hermes Agent Introduction on macOS", "Hermes Desktop and CLI Interchangeable Sessions", "Hermes Configuration Summary"; several sessions have empty titles
- Message counts per session ranged from 1 to 1396; max token counts shown include 84, 2, 4, 51, 34, 102
- Second query: SELECT COUNT(*), MIN/AVG/MAX(token_count) FROM messages WHERE token_count IS NOT NULL returned "0||||" meaning zero rows have a non-NULL token_count
- Exit code 0, no error

## Concepts
- SQLite
- Hermes state.db
- token_count

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
