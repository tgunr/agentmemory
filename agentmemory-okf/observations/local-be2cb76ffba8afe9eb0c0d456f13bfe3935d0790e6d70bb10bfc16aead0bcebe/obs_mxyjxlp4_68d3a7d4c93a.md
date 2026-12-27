---
type: CommandRun
title: SQLite query on kanban.db fails due to missing updated_at column
description: Terminal command querying tasks table in Hermes database
resource: agentmemory://observation/obs_mxyjxlp4_68d3a7d4c93a
tags: ["SQLite database schema", "SQL query error handling", "kanban tasks table", "commandrun"]
timestamp: 2026-12-22T10:19:17.656169+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes kanban SQLite database. The .tables command succeeded, listing seven tables including tasks. The subsequent SELECT query failed because the tasks table has no updated_at column, preventing the ORDER BY clause from executing. The query was attempting to retrieve recently updated tasks with non-empty workspace_path values.

## Facts
- Database path: /Users/davec/.hermes/kanban.db
- Tables in database: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs
- Failed query: select id, title, status, assignee, workspace_kind, workspace_path from tasks where workspace_path is not null and workspace_path != '' order by updated_at desc limit 20
- SQLite error: no such column: updated_at in the tasks table
- Command exit code: 1, status: error

## Concepts
- SQLite database schema
- SQL query error handling
- kanban tasks table

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
