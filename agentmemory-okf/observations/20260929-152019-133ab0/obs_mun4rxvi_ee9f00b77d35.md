---
type: FileRead
title: _default_spawn worker subprocess spawning logic
description: Read lines 2789+ of kanban_db_dispatch.py showing fire-and-forget hermes chat subprocess dispatch
resource: agentmemory://observation/obs_mun4rxvi_ee9f00b77d35
tags: ["kanban worker subprocess spawning", "profile-scoped environment isolation", "secret scrubbing for multiplex and routed homes", "fileread"]
timestamp: 2026-09-29T20:30:24.314071+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Read the _default_spawn function in kanban_db_dispatch.py, which implements fire-and-forget spawning of hermes chat worker subprocesses for kanban task dispatch. The function isolates worker environments by profile, scrubs secrets conditionally, strips gateway session routing vars, and injects task/board-scoped env vars so workers are confined to their claimed board.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Function _default_spawn spawns `hermes -p <profile> chat -q ...` as a fire-and-forget subprocess and returns child PID
- Returns Optional[int] PID so dispatcher can detect crashes before claim TTL expires; completion observed via worker complete/block transitions
- Raises ValueError if task.assignee is empty
- Normalizes profile name from task.assignee and resolves profile env; handles FileNotFoundError for isolated test fixtures
- Scrubs secrets when multiplex is active or home is routed; binds worker profile secret scope around build_subprocess_env
- Pops all _VAR_MAP keys from gateway.session_context so worker never inherits prior gateway turn routing
- Injects HERMES_HOME, HERMES_TENANT, HERMES_KANBAN_TASK, HERMES_KANBAN_WORKSPACE, HERMES_SESSION_SOURCE="kanban" into worker env
- board parameter pins HERMES_KANBAN_DB/HERMES_KANBAN_BOARD/workspaces_root so workers cannot see other boards

## Concepts
- kanban worker subprocess spawning
- profile-scoped environment isolation
- secret scrubbing for multiplex and routed homes

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
