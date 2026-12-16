---
type: CommandRun
title: Inspect tasks table schema
description: Querying SQLite schema for kanban.db
resource: agentmemory://observation/obs_mxorn3cp_02b90bd49fdd
tags: ["SQLite schema", "Circuit breaker pattern", "Task lifecycle management", "Workflow routing", "commandrun"]
timestamp: 2026-12-15T13:57:22.489347+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

The user executed a terminal command to inspect the schema of the tasks table in the kanban.db SQLite database. This reveals the data model for task management, including error handling, workflow state, and worker metadata.

## Facts
- Table name: tasks
- Primary key: id (TEXT)
- Includes circuit breaker support via consecutive_failures and last_failure_error
- Includes task lifecycle tracking (created_at, started_at, completed_at, current_run_id)
- Supports workflow routing via workflow_template_id and current_step_key
- Supports worker skill injection via JSON stored in schema (implied by comments)

## Concepts
- SQLite schema
- Circuit breaker pattern
- Task lifecycle management
- Workflow routing

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_
