---
type: CommandRun
title: SQLite query against Hermes state database for session metadata
description: Ran terminal command to read sessions table rows for 8 specific session IDs
resource: agentmemory://observation/obs_mxxxbl4p_9c3f5efd3740
tags: ["SQLite query", "session metadata", "Hermes state database", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T23:46:18.937612+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes SQLite state database to retrieve metadata for eight chat sessions. The results confirm successful execution and expose session titles, timestamps, message counts, sources, and model assignments, useful for session inventory or state auditing.

## Facts
- Database: ~/.hermes/state.db, table: sessions
- Columns queried: id, title, started_at (converted to local datetime), message_count, source, model
- 8 session rows returned, session IDs included local-prefixed UUIDs and one dated ID (20260929_071815_cfed8c)
- Most sessions use model kilo-auto/efficient; others include kilo-auto/free, ~anthropic/claude-haiku-latest, subquadratic/subq-savant-1.4
- Command exit code 0, status ok, duration 325ms

## Concepts
- SQLite query
- session metadata
- Hermes state database
- terminal command execution

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
