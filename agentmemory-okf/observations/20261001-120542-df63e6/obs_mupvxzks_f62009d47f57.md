---
type: FileRead
title: Read kanban_db_dispatch.py implementation
description: Examining worker command construction and logging logic
resource: agentmemory://observation/obs_mupvxzks_f62009d47f57
tags: ["CLI command construction", "log rotation", "database connection management", "worker process orchestration", "fileread"]
timestamp: 2026-10-01T18:46:28.439325+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 4
confidence: 1
---
# Summary

The user is inspecting the internal dispatch logic for Kanban workers. The code reveals how task arguments are mapped to CLI flags and how worker logs are managed and rotated to ensure persistence and avoid collisions.

## Facts
- The `_worker_argv` function constructs a CLI command for task workers, including flags for profile, skills, model/provider overrides, reasoning effort, and toolsets.
- Workers must use the `--cli` flag to avoid TUI-related protocol violations in non-TTY environments.
- `_open_worker_log` implements per-task append-mode logging with rotation, anchored at the board root to prevent collisions.
- The `retag_kanban_worker_sessions` function uses `hermes_state_registry` to manage database connections and avoid extra writer connections.

## Concepts
- CLI command construction
- log rotation
- database connection management
- worker process orchestration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
