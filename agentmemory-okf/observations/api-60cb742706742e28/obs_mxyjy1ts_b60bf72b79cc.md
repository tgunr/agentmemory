---
type: CommandRun
title: Queried kanban boards for PopClip/Hermes extension tasks
description: SQLite tasks table uses body, not description
resource: agentmemory://observation/obs_mxyjy1ts_b60bf72b79cc
tags: ["SQLite schema", "kanban task search", "commandrun"]
timestamp: 2026-12-22T10:19:38.560035+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

The command inspected the kanban database schema and attempted to find related tasks across two boards. The queries failed because the table stores task text in body rather than description, so future searches should use body instead.

## Facts
- Command searched develop and website kanban boards for task titles or descriptions containing PopClip or Hermes extension.
- The tasks table schema uses a body column; it has no description column.
- Both board queries failed with "no such column: description" and returned no matching task rows.
- Schema output included task status, priority, workspace, project, claim, and worker-related columns.

## Concepts
- SQLite schema
- kanban task search

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`

_Importance: 4 · Confidence: 1_
