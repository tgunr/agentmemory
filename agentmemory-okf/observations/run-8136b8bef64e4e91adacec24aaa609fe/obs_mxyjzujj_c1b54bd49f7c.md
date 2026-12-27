---
type: Error
title: Kanban SQLite query failed: tasks has no description column
description: Search for PopClip/opclip tasks across kanban boards
resource: agentmemory://observation/obs_mxyjzujj_c1b54bd49f7c
tags: ["SQLite schema mismatch", "Kanban task search", "error"]
timestamp: 2026-12-22T10:21:02.431493+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

The attempted SQLite lookup across all kanban board databases stopped because the tasks table does not expose a description column. The schema needs inspection before retrying the task search.

## Facts
- Command queried /home/davec/.hermes/kanban/boards/*/kanban.db for tasks matching title or description like PopClip/opclip.
- sqlite3.OperationalError: no such column: description.
- Query failed before printing matching task rows.

## Concepts
- SQLite schema mismatch
- Kanban task search

_Importance: 4 · Confidence: 1_
