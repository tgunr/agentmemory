---
type: CommandRun
title: Inspected kanban tasks table schema in SQLite
description: Ran sqlite3 .schema tasks against kanban.db in /Users/davec/.hermes
resource: agentmemory://observation/obs_mxyjxq16_b33173d1af6e
tags: ["SQLite schema", "kanban tasks table", "circuit breaker failure tracking", "goal mode worker loop", "任务管理数据库架构", "commandrun"]
timestamp: 2026-12-22T10:19:23.274058+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Executed a sqlite3 schema inspection of the tasks table in the Hermes kanban database. The output reveals a rich task management schema supporting status tracking, failure counting with circuit breaker logic, worker heartbeats, goal-mode loops, skill overrides, model overrides, and session/project scoping. The schema output was truncated near the end but captured the majority of column definitions and their inline documentation comments.

## Facts
- Database: kanban.db at /Users/davec/.hermes
- Table: tasks with columns id (TEXT PRIMARY KEY), title, body, assignee, status, priority, created_by, created_at/started_at/completed_at (INTEGER timestamps), workspace_kind/workspace_path/branch_name, claim_lock/claim_expires, tenant, result, idempotency_key
- Failure/circuit-breaker columns: consecutive_failures (INTEGER DEFAULT 0), worker_pid, last_failure_error, max_runtime_seconds, last_heartbeat_at, max_retries (per-task breaker override)
- Run/denormalized columns: current_run_id (pointer into task_runs), current_step_key, workflow_template_id
- Worker/skills columns: skills (JSON TEXT), model_override, goal_mode (INTEGER DEFAULT 0), goal_max_turns
- Session/project columns: session_id (indexed), project_id, block_kind, block_recurrences (DEFAULT 0), provider_override, reasoning (schema truncated at end)
- Command completed successfully (status ok, duration 116ms, no error)

## Concepts
- SQLite schema
- kanban tasks table
- circuit breaker failure tracking
- goal mode worker loop
- 任务管理数据库架构

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
