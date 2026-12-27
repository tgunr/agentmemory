---
type: FileRead
title: Read kanban_db_dispatch.py _default_spawn function
description: Lines 2870+ of hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjgh9y_18f8fc2d98d3
tags: ["subprocess environment isolation", "kanban task worker spawning", "secret scrubbing", "profile-scoped configuration", "fileread"]
timestamp: 2026-10-02T05:44:42.356084+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read the _default_spawn function which launches isolated hermes worker subprocesses for kanban task execution. The function handles profile resolution, secret scrubbing, environment isolation (scrubbing gateway session vars and launch profile env), and injects kanban-specific env vars so workers are scoped to their claimed board and task.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Function _default_spawn spawns fire-and-forget hermes CLI subprocess for task execution
- Returns child PID for crash detection before claim TTL expires
- Sets env vars: HERMES_HOME, HERMES_TENANT, HERMES_KANBAN_TASK, HERMES_KANBAN_WORKSPACE, HERMES_SESSION_SOURCE="kanban"
- Scrubs gateway session context variables from env (_VAR_MAP) so worker doesn't inherit prior routing
- Uses build_subprocess_env with secret scrubbing when multiplex active or home is routed
- Calls strip_launch_profile_env to prevent launch profile .env/TERMINAL_* leaking to worker
- Raises ValueError if task has no assignee

## Concepts
- subprocess environment isolation
- kanban task worker spawning
- secret scrubbing
- profile-scoped configuration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
