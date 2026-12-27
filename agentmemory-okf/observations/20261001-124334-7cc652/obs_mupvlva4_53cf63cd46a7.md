---
type: Error
title: KB check script fails: tasks table lacks updated_at column
description: Running /tmp/kb_check.py with the project venv Python raised sqlite3.OperationalError and exited 1
resource: agentmemory://observation/obs_mupvlva4_53cf63cd46a7
tags: ["SQLite schema mismatch", "debug script", "tasks table query", "error"]
timestamp: 2026-10-01T18:37:02.999444+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

The knowledge-base check script attempted to query the tasks table including updated_at, but that column does not exist in the schema, so the check aborted. This indicates a schema or query mismatch that needs resolving before the script can report task statuses.

## Facts
- Command used /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python /tmp/kb_check.py
- Script line 4 runs SELECT id, title, status, assignee, updated_at FROM tasks WHERE id IN ('t_5054147f','t_9a0b8774','t_d99dd92e','t_c971f783')
- sqlite3 raised OperationalError: no such column: updated_at
- Exit code was 1

## Concepts
- SQLite schema mismatch
- debug script
- tasks table query

## Files
- `/tmp/kb_check.py`

_Importance: 5 · Confidence: 1_
