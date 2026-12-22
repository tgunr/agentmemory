---
type: CommandRun
title: Queried Hermes SQLite state database for archived sessions
description: Terminal command searched ~/.hermes/state.db and profile DBs for sessions matching local-3%
resource: agentmemory://observation/obs_mxxxh7ch_39dc95f70070
tags: ["SQLite database query", "Hermes state database", "session archiving", "cron sessions", "local sessions", "commandrun"]
timestamp: 2026-12-21T23:50:41.009745+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect archived Hermes sessions across multiple SQLite state databases. It returned session records from /Users/davec/.hermes/state.db with IDs prefixed local-3, showing dates from late October through November 2026, sources including gui, cron, local, and oneshot, and all records marked archived but not hidden. The output was capped at 40 lines.

## Facts
- Command queried sqlite3 on ~/.hermes/state.db, ~/.hermes/profiles/*/state.db, ~/.hermes/_retired/*/state.db, ~/.hermes/state.db.1.db
- SQL filtered sessions WHERE id LIKE 'local-3%' and selected id, title, started_at, message_count, source, archived, hidden
- Results came from /Users/davec/.hermes/state.db only; other paths produced no output
- Sessions spanned 2026-10-23 to 2026-11-16+, all archived=1, hidden=0
- Session sources observed: gui, cron, local, oneshot
- Command duration 414ms, status ok, no error; output truncated by head -40
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45; Tool call ID: call_b0a86e03f1bc11e7eabf50a1

## Concepts
- SQLite database query
- Hermes state database
- session archiving
- cron sessions
- local sessions

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
