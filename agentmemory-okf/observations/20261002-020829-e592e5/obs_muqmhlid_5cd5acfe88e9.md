---
type: CommandRun
title: Kanban task status and assignee counts
description: SQLite query on ~/.hermes/kanban.db summarizing task distribution
resource: agentmemory://observation/obs_muqmhlid_5cd5acfe88e9
tags: ["SQLite aggregation queries", "kanban task tracking", "status and assignee grouping", "commandrun"]
timestamp: 2026-10-02T07:09:33.346620+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

A terminal command queried the kanban database to aggregate tasks by status and assignee. The results show 10 total tasks, mostly completed (8 done), with one running and one blocked, revealing task throughput and workload distribution across assignees.

## Facts
- Query grouped tasks by status and assignee in ~/.hermes/kanban.db using sqlite3 -header -column
- Total task count is 10
- done/default: 6 tasks
- blocked/default: 1 task
- running/default: 1 task
- done/designer: 1 task
- done/systems: 1 task
- Command exited with code 0; stderr suppressed with 2>/dev/null

## Concepts
- SQLite aggregation queries
- kanban task tracking
- status and assignee grouping

## Files
- `~/.hermes/kanban.db`

_Importance: 2 · Confidence: 1_
