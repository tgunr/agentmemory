---
type: Search
title: Search for set_model_override in kanban_db.py
description: Locating model override implementation in database logic
resource: agentmemory://observation/obs_mupvyftl_6f16ebc1f253
tags: ["model override", "sqlite3", "task management", "rate-limit recovery", "search"]
timestamp: 2026-10-01T18:46:49.180529+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 5
confidence: 1
---
# Summary

The search successfully located the `set_model_override` function within the Kanban database module. This function allows for per-task model and provider overrides, which is critical for managing task dispatching and rate-limit recovery.

## Facts
- The function `set_model_override` is located in `kanban_db.py` around line 1585.
- It accepts a `sqlite3.Connection`, `task_id`, `model`, and optional `provider`.
- Setting an empty model clears both model and provider overrides.
- Overrides can be set while a task is "running", applying to the next dispatch (rate-limit-recovery flow).
- Implementation uses a helper `_set_task_override` to handle SQL updates and event logging.

## Concepts
- model override
- sqlite3
- task management
- rate-limit recovery

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
