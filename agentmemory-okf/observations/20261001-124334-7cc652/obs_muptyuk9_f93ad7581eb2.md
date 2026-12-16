---
type: CommandRun
title: Inspect kanban.db tasks schema and specific tasks
description: Querying SQLite database for task metadata and schema verification
resource: agentmemory://observation/obs_muptyuk9_f93ad7581eb2
tags: ["SQLite schema", "database inspection", "task management system", "commandrun"]
timestamp: 2026-10-01T17:51:09.366307+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

The user attempted to query specific task records from the kanban.db SQLite database. The operation failed because the 'attempts' column does not exist in the tasks table, which instead uses 'consecutive_failures'.

## Facts
- The tasks table contains columns: id, title, body, assignee, status, priority, created_by, created_at, started_at, completed_at, workspace_kind, workspace_path, branch_name, claim_lock, claim_expires, tenant, result, idempotency_key, consecutive_failures, worker_pid, last_failure_error, max_runtime_seconds, last_heartbeat_at.
- A query attempting to select 'attempts' failed with: "Error: in prepare, no such column: attempts".
- The schema uses 'consecutive_failures' instead of 'attempts'.

## Concepts
- SQLite schema
- database inspection
- task management system

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
