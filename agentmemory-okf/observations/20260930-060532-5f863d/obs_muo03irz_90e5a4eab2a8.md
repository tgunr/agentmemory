---
type: CommandRun
title: Query revealed two blocked kanban tasks with python-3.14 worker failures
description: sqlite3 query on kanban.db for hermes_cli errors or blocked status
resource: agentmemory://observation/obs_muo03irz_90e5a4eab2a8
tags: ["SQLite query", "kanban blocked tasks", "hermes CLI worker failure", "hermes_cli", "commandrun"]
timestamp: 2026-09-30T11:07:12.717031+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A diagnostic sqlite3 command was run against /Users/davec/.hermes/kanban.db to find blocked tasks or tasks with hermes_cli errors. Two blocked tasks were returned, both showing worker process exit code 1 and referencing the python-3.14 tool path in their failure output, indicating a recurring worker execution issue affecting image preprocessing and session gateway integration work.

## Facts
- Task t_08fc10a2 is blocked, assignee "develop", title "Preprocess images and convert formats for training", worker pid 43145 exited code 1
- Task t_d7ec1037 is blocked, assignee "default", title "Integrate session gateway, profile, and project co...", worker pid 46471 exited code 1
- Both tasks reference "/Users/davec/.hermes/tools/python-3.14" in their last failure output
- Query filtered tasks where last_failure_error like '%hermes_cli%' or status='blocked', ordered by id

## Concepts
- SQLite query
- kanban blocked tasks
- hermes CLI worker failure
- hermes_cli

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
