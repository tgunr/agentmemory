---
type: file_edit
title: Update session title in ~/.hermes/state.db with backup
description: Python/sqlite3 script backed up the state DB and rewrote a session title
resource: agentmemory://observation/obs_mtfzjs80_9f33f82bf09a
tags: ["SQLite session metadata update", "sqlite3 backup before mutation", "Hermes state database", "session title management", "file_edit"]
timestamp: 2026-08-30T15:50:00.091952+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A Python script copied the Hermes session database to a timestamped backup, then updated one session's title via sqlite3 and verified the write by re-reading the row. This preserves recoverability if the metadata edit was unwanted.

## Facts
- Database used: ~/.hermes/state.db (expanded to /Users/davec/.hermes/state.db)
- Backup created at /Users/davec/.hermes/state.db.bak.title.20260830_104957 before modification
- Session id targeted: 20260829_222726_fc5140
- New session title set: "Fix /optimize slash command: save prompt, suggest, apply; resolve internal-error and quote ValueError"
- UPDATE sessions SET title=? WHERE id=? committed, then re-SELECT confirmed the title persisted
- Script ran successfully (exit code 0) in ~16.76 seconds with no tool calls

## Concepts
- SQLite session metadata update
- sqlite3 backup before mutation
- Hermes state database
- session title management

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/state.db.bak.title.20260830_104957`

_Importance: 4 · Confidence: 1_
