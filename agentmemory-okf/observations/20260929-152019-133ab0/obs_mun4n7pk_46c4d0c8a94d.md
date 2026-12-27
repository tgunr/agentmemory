---
type: FileRead
title: Read `_default_spawn` in kanban_db_dispatch.py
description: Fire-and-forget hermes subprocess spawner for kanban tasks (offset 2789)
resource: agentmemory://observation/obs_mun4n7pk_46c4d0c8a94d
tags: ["kanban dispatch", "subprocess spawning", "secret scrubbing", "profile isolation", "fileread"]
timestamp: 2026-09-29T20:26:43.774048+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

Read the spawn implementation used by the kanban dispatcher to launch a worker subprocess for a claimed task. It carefully isolates the child's environment: resolves the assignee profile, scrubs secrets for routed/multiplexed homes, strips gateway session routing, and injects kanban-specific variables including board pinning and TERMINAL_CWD handling.

## Facts
- Function: `_default_spawn(task: Task, workspace: str, *, board: Optional[str] = None) -> Optional[int]` in /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Spawns `hermes -p <profile> chat -q ...` subprocess and returns child PID; completion observed via worker's own transitions
- Requires task.assignee, else raises ValueError
- Resolves profile via normalize_profile_name/resolve_profile_env; profile_home may be None for isolated test fixtures
- Secret scrubbing: routed-home detection via _is_routed_home; builds env under _worker_profile_scope; scrub_secrets = is_multiplex_active() or routed
- Strips session-context routing vars (gateway.session_context._VAR_MAP) from env
- Injects HERMES_HOME, HERMES_TENANT, HERMES_KANBAN_TASK, HERMES_KANBAN_WORKSPACE, HERMES_SESSION_SOURCE=kanban into child env
- board pins HERMES_KANBAN_DB / HERMES_KANBAN_BOARD / workspaces_root so workers cannot see other boards
- strip_launch_profile_env called when profile_home present to avoid leaking launch profile .env/TERMINAL policy

## Concepts
- kanban dispatch
- subprocess spawning
- secret scrubbing
- profile isolation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 6 · Confidence: 1_
