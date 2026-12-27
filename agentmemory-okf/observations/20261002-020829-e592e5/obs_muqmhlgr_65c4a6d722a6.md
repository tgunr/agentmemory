---
type: CommandRun
title: Inspect kanban.db tables and tasks schema
description: sqlite3 kanban.db in ~/.hermes
resource: agentmemory://observation/obs_muqmhlgr_65c4a6d722a6
tags: ["SQLite kanban schema", "task lifecycle", "circuit breaker", "commandrun"]
timestamp: 2026-10-02T07:09:33.288209+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

A terminal command listed the kanban database tables and the tasks table schema. The schema reveals a rich task model with workspace, claim, failure-tracking, heartbeat, and workflow-routing fields.

## Facts
- Database location: ~/.hermes/kanban.db
- Tables: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs
- tasks.id is TEXT primary key; title TEXT NOT NULL; status TEXT NOT NULL
- tasks has workspace fields: workspace_kind (default 'scratch'), workspace_path, branch_name
- tasks has claim fields: claim_lock, claim_expires
- tasks has consecutive_failures INTEGER NOT NULL DEFAULT 0 with circuit breaker in _record_task_failure
- tasks has worker_pid, last_failure_error, max_runtime_seconds, last_heartbeat_at, current_run_id
- tasks has workflow_template_id and current_step_key (forward-compat v2, ignored by v1 dispatcher)
- tasks has force-loaded skills stored as JSON (appended to dispatcher --skills kanban-worker)

## Concepts
- SQLite kanban schema
- task lifecycle
- circuit breaker

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
