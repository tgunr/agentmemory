---
type: CommandRun
title: Inspect Hermes kanban database tables and project record
description: Ran sqlite3 queries against ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muo31e3c_e68250995bea
tags: ["SQLite database", "kanban schema inspection", "Hermes", "commandrun"]
timestamp: 2026-09-30T12:29:32.181659+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 4
confidence: 1
---
# Summary

The agent inspected the Hermes kanban SQLite database to enumerate tables and look up project p_770c6748. The database holds task-oriented tables (tasks, task_comments, task_attachments, task_events, task_links, task_runs, kanban_notify_subs). The project lookup produced no matching row output; instead a schema fragment surfaced showing a table with project_id, block_kind, block_recurrences, provider_override, reasoning_effort, completion_contract, and worker_started_at columns.

## Facts
- Database: ~/.hermes/kanban.db
- Tables listed: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs
- Query for project id p_770c6748 returned no visible project rows
- Schema fragment shows columns: project_id TEXT, block_kind TEXT, block_recurrences INTEGER NOT NULL DEFAULT 0, provider_override TEXT, reasoning_effort TEXT, completion_contract TEXT, worker_started_at INTEGER
- Exit code 0, no errors

## Concepts
- SQLite database
- kanban schema inspection
- Hermes

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
