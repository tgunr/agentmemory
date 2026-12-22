---
type: Search
title: Found dispatch_once definition and usages across hermes-agent
description: Search results for dispatcher-related patterns in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muqjgdga_ffac5850cd73
tags: ["dispatch_once", "kanban dispatcher", "_dispatch_once_locked", "_dispatch_tick_lock", "run_daemon loop", "SQLite WAL corruption", "dispatch_once", "kanbanディスパッチャー", "search"]
timestamp: 2026-10-02T05:44:37.396252+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

A search for dispatch_once|kanban_dispatch_loop|Thread.*dispatch patterns returned 30 matches across 15 files. The core dispatcher logic lives in hermes_cli/kanban_db_dispatch.py, where dispatch_once orchestrates kanban board processing with locking, concurrency caps, and failure accounting. Multiple components including the kanban watchers gateway, CLI ops, dashboard plugin API, and tests invoke dispatch_once, with tests specifically guarding against board-lock conflicts and SQLite WAL corruption.

## Facts
- dispatch_once is defined in hermes_cli/kanban_db_dispatch.py at line 1953, wrapping _dispatch_once_locked (line 2328) in a non-blocking _dispatch_tick_lock
- The run_daemon loop (line 3028) calls dispatch_once every interval seconds and exits cleanly
- dispatch_once is called by gateway/kanban_watchers_dispatcher.py (lines 175, 189, 210), plugins/kanban/dashboard/plugin_api.py (1261), hermes_cli/kanban_ops.py (85), and evals/kanban_graph_identity.py (61)
- Tests cover board-lock skipping behavior in tests/hermes_cli/test_kanban_dispatch_lock.py (lines 7, 46, 60) and dry-run invocations in tests/hermes_cli/test_kanban_db_repair.py (lines 214-218)
- docstring states dispatch_once handles crash/stale/orphan detection, failure accounting, respawn circuit breaker, memory-aware concurrency caps, worker spawning, and log rotation
- kanban_db.py line 246 notes dispatch_once fires strictly AFTER _dispatch_tick_lock release to avoid multi-writer SQLite WAL corruption

## Concepts
- dispatch_once
- kanban dispatcher
- _dispatch_once_locked
- _dispatch_tick_lock
- run_daemon loop
- SQLite WAL corruption
- dispatch_once
- kanbanディスパッチャー

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_dispatch_lock.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_db_repair.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/evals/kanban_graph_identity.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
