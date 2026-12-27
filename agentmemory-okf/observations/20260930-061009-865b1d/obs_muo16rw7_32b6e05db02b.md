---
type: CommandRun
title: Inspected kanban SQLite database tables and task edges
description: Ran terminal command against ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muo16rw7_32b6e05db02b
tags: ["SQLite database", "kanban schema", "task_edges", "commandrun"]
timestamp: 2026-09-30T11:37:44.116181+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes kanban SQLite database schema by listing tables and querying task_edges for relationships between specific task IDs. The .tables command succeeded, showing seven tables including tasks and task_links, but the edge query returned no matches, suggesting either missing edges or that task_edges is not present in this schema.

## Facts
- Database tables in ~/.hermes/kanban.db: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs
- Query for task_edges rows matching task IDs t_d7ec1037, t_39a7202a, t_b5f9be1e, t_107d4634, t_b3d23c77 returned no results (grep exit code 1)
- The task_edges table may not exist or contain no edges for the specified task IDs

## Concepts
- SQLite database
- kanban schema
- task_edges

## Files
- `~/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_
