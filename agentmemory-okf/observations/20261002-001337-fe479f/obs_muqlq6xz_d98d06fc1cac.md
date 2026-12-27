---
type: CommandRun
title: SQLite tasks table schema inspected
description: queried ~/.hermes/kanban.db via PRAGMA table_info(tasks)
resource: agentmemory://observation/obs_muqlq6xz_d98d06fc1cac
tags: ["SQLite schema inspection", "kanban database", "PRAGMA table_info", "commandrun"]
timestamp: 2026-10-02T06:48:14.756286+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 against ~/.hermes/kanban.db to inspect the tasks table schema using PRAGMA table_info. The command returned all 25 column definitions, revealing a task-tracking schema with fields for identity, status, priority, timestamps, workspace context, claim locking, tenant, worker execution metadata, and workflow template references. This establishes the underlying data model for the kanban system.

## Facts
- Database path: ~/.hermes/kanban.db
- Table: tasks with 25 columns (indexed 0-24)
- Column id: TEXT, pk=1, notnull=0
- Column title: TEXT, notnull=1
- Column status: TEXT, notnull=1
- Column priority: INTEGER, default=0
- Column created_at: INTEGER, notnull=1
- Column workspace_kind: TEXT, notnull=1, default='scratch'
- Column consecutive_failures: INTEGER, notnull=1, default=0
- Other columns include body, assignee, created_by, started_at, completed_at, workspace_path, branch_name, claim_lock, claim_expires, tenant, result, idempotency_key, worker_pid, last_failure_error, max_runtime_seconds, last_heartbeat_at, current_run_id, workflow_template_id
- Exit code: 0, no error

## Concepts
- SQLite schema inspection
- kanban database
- PRAGMA table_info

## Files
- `~/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
