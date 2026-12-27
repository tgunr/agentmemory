---
type: CommandRun
title: Inspect _default_spawn in kanban_db_dispatch.py
description: Grepped and read the worker-spawn function to understand preflight and environment handling
resource: agentmemory://observation/obs_mxyjzj85_f57281c66ea5
tags: ["kanban worker dispatch", "worker preflight / model resolution", "profile resolution and env scoping", "secret scrubbing and subprocess environment", "multiplexed gateway routing isolation", "commandrun"]
timestamp: 2026-12-22T10:20:47.765730+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A grep and read of kanban_db_dispatch.py located the `_default_spawn` worker-launch function and its preflight guard. The review clarified how child processes are spawned, scoped to the correct profile/board, and stripped of routing and ambient secrets. This matters for understanding worker isolation and crash detection before claim TTLs expire.

## Facts
- `def _default_spawn(task: Task, workspace: str, *, board: Optional[str] = None) -> Optional[int]` is defined at hermes_cli/kanban_db_dispatch.py:2501.
- It fires a fire-and-forget worker client `hermes_cli.kanban_worker_client` and returns the child PID so the dispatcher can detect crashes before the claim TTL expires; completion is still observed via the worker's own `complete` / `block` transitions.
- The optional `board` pins the child's HERMES_KANBAN_DB / HERMES_KANBAN_BOARD / workspaces_root to the board the task was claimed from, so workers cannot see other boards.
- It calls `refuse_unresolved_model(task, workspace, board)` (imported at line 2512; `ProfileConfigUnavailable` imported at line 1980) before any worker exists when no model can be resolved, raising instead of spawning.
- Profile is normalized via `normalize_profile_name(task.assignee)` and env resolved with `resolve_profile_env` (falls back to None for isolated test fixtures).
- It detects routed homes with `_is_routed_home(profile_home)` and binds `_worker_profile_scope(profile_home)` while building env, using `build_subprocess_env(scrub_secrets=is_multiplex_active() or routed, inherit_profile_home=True)`; routed homes then get `worker_client_env(env, profile_home)`.
- All keys in `gateway.session_context._VAR_MAP` are popped from the env so the detached dispatcher's routing does not leak into the worker.

## Concepts
- kanban worker dispatch
- worker preflight / model resolution
- profile resolution and env scoping
- secret scrubbing and subprocess environment
- multiplexed gateway routing isolation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
