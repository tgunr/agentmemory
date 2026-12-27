---
type: CommandRun
title: Inspect kanban task_events schema and logs directory
description: SQLite schema dump plus recent log file listing
resource: agentmemory://observation/obs_mxyjyinc_c194fc5c50c1
tags: ["SQLite schema", "event sourcing", "kanban task events", "commandrun"]
timestamp: 2026-12-22T10:20:00.360700+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Inspected the kanban database schema for the task_events table and listed recent log files. The schema confirms an event-sourcing style table keyed by task/run with a partial index excluding heartbeat events. Logs are per-task files under the kanban logs directory.

## Facts
- task_events table has columns: id (PK autoincrement), task_id (TEXT NOT NULL), run_id (INTEGER), kind (TEXT NOT NULL), payload (TEXT), created_at (INTEGER NOT NULL)
- Indexes: idx_events_task on (task_id, created_at); idx_events_run on (run_id, id); idx_events_non_heartbeat partial index on (task_id, id) WHERE kind != 'heartbeat'
- Logs stored in /home/davec/.hermes/kanban/logs/ with t_*.log filenames
- Log files vary in size (67 bytes to ~600KB) and permissions; most recent entries dated Dec 19-18

## Concepts
- SQLite schema
- event sourcing
- kanban task events

## Files
- `/home/davec/.hermes/kanban.db`
- `/home/davec/.hermes/kanban/logs/`

_Importance: 3 · Confidence: 1_
