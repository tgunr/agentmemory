---
type: FileRead
title: Read of _dispatch_once_locked dispatcher tick function
description: kanban_db_dispatch.py lines 2328-2401, core kanban task spawning logic
resource: agentmemory://observation/obs_muqjgqaw_42b0e505f556
tags: ["kanban dispatcher tick", "task spawn budget", "per-profile concurrency cap #21582", "review lane reservation", "reclaim stale crashed tasks", "ディスパッチャティック", "プロフィール同時実行キャップ", "fileread"]
timestamp: 2026-10-02T05:44:54.053569+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 6
confidence: 1
---
# Summary

The agent read a section of kanban_db_dispatch.py containing the _dispatch_once_locked function, which is the core dispatcher tick. It covers task reclamation, spawn budgeting, per-profile concurrency caps (#21582), and review-lane slot reservation. Understanding this is key to how tasks are claimed and spawned across the kanban system.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Function _dispatch_once_locked performs one dispatcher tick: reclaim stale/crashed running tasks, promote todo -> ready, then atomically claim spawnable ready/review rows
- Calls spawn_fn(task, workspace_path, board) -> Optional[int] and records the PID so later ticks catch crashes before TTL
- Budget logic delegated to _tick_spawn_budget; if may_spawn is False, returns early
- Per-profile concurrency cap (#21582) tracks running workers per assignee via SELECT assignee, COUNT(*) FROM tasks WHERE status='running' GROUP BY assignee
- Review-lane reservation holds one budget slot back when spawnable review work exists, to prevent ready backlog from starving reviews
- ready_rows and review_rows are fetched via _lane_rows(conn, lane_name)
- default_assignee is resolved via _resolve_default_assignee before lane processing
- Output was truncated at line 2401 inside the ready_rows iteration loop

## Concepts
- kanban dispatcher tick
- task spawn budget
- per-profile concurrency cap #21582
- review lane reservation
- reclaim stale crashed tasks
- ディスパッチャティック
- プロフィール同時実行キャップ

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 6 · Confidence: 1_
