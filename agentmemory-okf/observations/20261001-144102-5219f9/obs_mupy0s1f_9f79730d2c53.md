---
type: CommandRun
title: SQLite query failed: missing metadata column in kanban tasks table
description: Terminal command run in /Users/davec/Desktop/DXF/imgtagplus-fork to inspect task t_5dcb6595
resource: agentmemory://observation/obs_mupy0s1f_9f79730d2c53
tags: ["SQLite", "database schema", "kanban task tracking", "commandrun"]
timestamp: 2026-10-01T19:44:37.872767+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to read task t_5dcb6595 and its comments from the Hermes kanban SQLite database. The query failed because the tasks table has no metadata column, so only the error message was returned. No comments were found or output for that task.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Database: ~/.hermes/kanban.db
- Task ID queried: t_5dcb6595
- Query SELECT body, metadata FROM tasks WHERE id='t_5dcb6595' failed with: no such column: metadata
- Task comments query returned empty output
- Exit code was 0 despite the sqlite3 prepare error

## Concepts
- SQLite
- database schema
- kanban task tracking

## Files
- `~/.hermes/kanban.db`

_Importance: 2 · Confidence: 1_
