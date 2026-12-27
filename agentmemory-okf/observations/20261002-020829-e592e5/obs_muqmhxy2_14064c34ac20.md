---
type: CommandRun
title: kanban.db task run and project query
description: Inspected task run outcomes, pinned skills, and projects with sqlite3
resource: agentmemory://observation/obs_muqmhxy2_14064c34ac20
tags: ["SQLite queries", "kanban task runs", "task outcome diagnostics", "retry and failure patterns", "workflow template pinning", "commandrun"]
timestamp: 2026-10-02T07:09:49.464203+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic queried ~/.hermes/kanban.db for task run history, pinned skills/workflow templates, and projects. It showed several tasks with retry-like failures before completion, one task with failed runs and no completion, and no visible pinned skills or projects. The nonzero exit code may indicate a query or database issue worth checking.

## Facts
- Command changed to ~/.hermes and ran sqlite3 queries on kanban.db.
- Task run summary returned 10 task_ids.
- t_5054147f had 4 runs, 1 completed, and outcomes crashed, rate_limited, timed_out, completed.
- t_5dcb6595 had 3 runs, 1 completed, and outcomes timed_out, gave_up, completed.
- t_78016498 had 2 runs, 1 completed, and outcomes reclaimed, completed.
- t_83cf9a23 had 2 runs, 0 completed, and outcomes spawn_failed, gave_up.
- t_9a0b8774, t_9d07b2ef, t_9f55ed61, t_c971f783, and t_d99dd92e each had 1 run and 1 completed.
- t_f8d7ce26 had 1 run and 0 completed, with no outcome text printed.
- The pinned skills and workflow template query returned no rows.
- The projects query returned no project rows.
- The command exited with code 1.

## Concepts
- SQLite queries
- kanban task runs
- task outcome diagnostics
- retry and failure patterns
- workflow template pinning

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
