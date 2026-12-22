---
type: CommandRun
title: SQLite query of Hermes session state database
description: queried ~/.hermes/state.db for sessions between 2026-12-18 and 2026-12-21
resource: agentmemory://observation/obs_mxxxg92i_a3fe25ba555c
tags: ["SQLite database query", "session state inspection", "Hermes state.db", "cron monitoring sessions", "commandrun"]
timestamp: 2026-12-21T23:49:56.586254+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes state SQLite database to list all sessions within a date range. The results reveal recurring "Important-mail monitor" cron-triggered sessions with varying message counts, all unarchived and visible. The query executed without error.

## Facts
- Tool: terminal, command: sqlite3 -separator ' | ' ~/.hermes/state.db
- Query selected sessions where started_at BETWEEN strftime('%s','2026-12-18') AND strftime('%s','2026-12-21'), ordered by started_at
- Columns returned: id, title, started_at, last_activity_at, archived, hidden, message_count, source
- Output shows multiple "Important-mail monitor · Dec 17/18" sessions with source "cron"
- Sessions are non-archived, non-hidden, with message counts ranging from 10-48
- Command completed successfully in 137ms, status: ok
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

## Concepts
- SQLite database query
- session state inspection
- Hermes state.db
- cron monitoring sessions

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
