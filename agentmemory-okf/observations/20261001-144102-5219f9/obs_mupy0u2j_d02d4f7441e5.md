---
type: CommandRun
title: SQLite schema inspection reveals missing 'summary' column in tasks table
description: kanban.db task query failed due to column name mismatch
resource: agentmemory://observation/obs_mupy0u2j_d02d4f7441e5
tags: ["SQLite database schema", "SQL column name mismatch", "kanban task database", "commandrun"]
timestamp: 2026-10-01T19:44:40.505526+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the SQLite kanban database schema and attempted to read task t_5dcb6595. The PRAGMA table_info output showed the tasks table uses a 'title' column rather than 'summary', causing the SELECT query to fail with a missing column error and exit code 1, which prevented the task_events query from running.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Database: ~/.hermes/kanban.db
- tasks table has 39 columns (indices 0-38); column 1 is 'title' (TEXT, NOT NULL), no 'summary' column exists
- Query SELECT summary, result, status, updated_at FROM tasks WHERE id='t_5dcb6595' failed with "no such column: summary"
- Task ID queried: t_5dcb6595
- Exit code: 1; subsequent task_events query was not executed

## Concepts
- SQLite database schema
- SQL column name mismatch
- kanban task database

## Files
- `~/.hermes/kanban.db`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 3 · Confidence: 1_
