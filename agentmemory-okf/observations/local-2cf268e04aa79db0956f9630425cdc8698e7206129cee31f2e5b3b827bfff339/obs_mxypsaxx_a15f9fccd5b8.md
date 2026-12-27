---
type: CommandRun
title: SQLite query failed: missing column 'summary' in tasks table
description: Kanban board DB at /home/davec/.hermes/kanban/boards/develop/kanban.db
resource: agentmemory://observation/obs_mxypsaxx_a15f9fccd5b8
tags: ["SQLite database schema mismatch", "kanban board task query", "hermes_tools terminal execution", "commandrun"]
timestamp: 2026-12-22T13:03:08.133487+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

A Python code cell queried the develop kanban SQLite database for task t_e558747b, but the SELECT statement referenced a non-existent column 'summary' on the tasks table, causing the query to fail. The tool itself reported success (exit_code 0), so the failure is a schema mismatch rather than an execution error. This indicates the kanban DB schema does not include a summary column on tasks, and any code reading task details must adjust its column list.

## Facts
- Tool execute_code ran via hermes_tools terminal, duration 7549ms, exit_code 0
- SQL query targeted task id 't_e558747b' selecting columns id, title, status, summary
- SQLite error: "no such column: summary" — the tasks table lacks a summary column
- Second statement attempted to select comments where task_id='t_e558747b' (output not shown due to first error)
- Kernel execution_count 3, session mode reused, stdout 150 bytes

## Concepts
- SQLite database schema mismatch
- kanban board task query
- hermes_tools terminal execution

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`

_Importance: 3 · Confidence: 1_
