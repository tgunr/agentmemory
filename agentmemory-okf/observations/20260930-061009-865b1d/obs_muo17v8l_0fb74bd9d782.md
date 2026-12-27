---
type: CommandRun
title: Inspect task_links schema and task lookup
description: sqlite3 queries against ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muo17v8l_0fb74bd9d782
tags: ["SQLite database schema", "task_links parent-child relationship", "kanban task tracking", "commandrun"]
timestamp: 2026-09-30T11:38:35.106238+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Ran two sqlite3 commands against ~/.hermes/kanban.db: pragma table_info(task_links) revealed a parent-child link table with parent_id and child_id as TEXT primary key columns, and a select for task t_107d4634 returned no row, indicating the task likely does not exist. This inspects the kanban task relationship structure.

## Facts
- task_links table schema: parent_id (TEXT, notnull=1, pk position 1), child_id (TEXT, notnull=1, pk position 2)
- Database path: ~/.hermes/kanban.db
- Select for task id=t_107d4634 returned no data row (only separator === printed)
- tasks table includes columns id, status, parents

## Concepts
- SQLite database schema
- task_links parent-child relationship
- kanban task tracking

## Files
- `~/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
