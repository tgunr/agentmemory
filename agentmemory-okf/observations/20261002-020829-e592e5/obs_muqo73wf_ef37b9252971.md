---
type: CommandRun
title: Hermes kanban CLI help and task inspection
description: Explored reassign/assign subcommands and queried non-terminal tasks in ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muqo73wf_ef37b9252971
tags: ["hermes kanban CLI", "kanban task reassignment", "sqlite3 database query", "commandrun"]
timestamp: 2026-10-02T07:57:23.197507+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The user inspected the Hermes kanban CLI help for reassign and assign subcommands, then queried the kanban SQLite database for tasks not in done or archived status. The result shows two blocked tasks assigned to the default profile with two consecutive failures each, indicating they may need reassignment or reclamation.

## Facts
- `hermes kanban reassign` takes task_id and profile (or 'none' to unassign); options: --reclaim (required if task is running), --reason REASON
- `hermes kanban assign` takes task_id and profile (or 'none' to unassign); no additional options
- Two tasks are blocked and not done/archived: t_f8d7ce26 and t_83cf9a23, both assigned to 'default' with 2 consecutive failures
- Database queried: ~/.hermes/kanban.db using sqlite3 -header -column

## Concepts
- hermes kanban CLI
- kanban task reassignment
- sqlite3 database query

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
