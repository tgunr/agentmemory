---
type: CommandRun
title: Queried kanban DB for popup/bottom-rail tasks and schema
description: sqlite3 queries on ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muo177qu_cc24d7c11060
tags: ["SQLite kanban database", "task_links relationships", "project popup", "bottom rail context", "task schema", "commandrun"]
timestamp: 2026-09-30T11:38:04.659438+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Ran three sqlite3 queries against the Hermes kanban database: finding tasks matching "bottom rail" or "popup" (returned two todo tasks), listing task_links relationships, and dumping the tasks table schema via pragma. The results surface active work on project popup and bottom-rail context switching, plus the schema reveals workflow/state tracking fields such as claim_lock, consecutive_failures, goal_mode, and heartbeat/run tracking.

## Facts
- Task t_39a7202a "Build the project popup and switching flow" has status todo
- Task t_107d4634 "Test bottom-rail context and project switching" has status todo
- task_links shows relationships including t_39a7202a -> t_107d4634 and both linking to shared parents like t_dbed2666 and t_cb09befd
- tasks table has 30 columns including id, title, body, status, priority, created_at, started_at, completed_at, claim_lock, consecutive_failures, goal_mode, workflow_template_id
- Database located at ~/.hermes/kanban.db; all three queries exited with code 0

## Concepts
- SQLite kanban database
- task_links relationships
- project popup
- bottom rail context
- task schema

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
