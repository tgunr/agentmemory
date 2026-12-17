---
type: FileRead
title: Read kanban_db_dispatch.py implementation
description: Examining worker crash detection and lifecycle hook logic
resource: agentmemory://observation/obs_muqjh41r_dea3b1a50fa4
tags: ["worker crash detection", "lifecycle hooks", "task reclamation", "sqlite3 connection management", "rate limiting", "fileread"]
timestamp: 2026-10-02T05:45:11.868216+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

The user is inspecting the implementation of worker crash detection in the Kanban dispatch system. The code reveals how stale tasks are reclaimed and how lifecycle hooks are dispatched following worker exits or crashes.

## Facts
- The function `detect_crashed_workers` reclaims "running" tasks if the associated worker PID is no longer alive.
- It distinguishes between actual crashes and rate-limited exits using `KANBAN_RATE_LIMIT_EXIT_CODE`.
- The function uses side-channel attributes `_last_auto_blocked` and `_last_rate_limited` to provide status without changing the return type.
- It triggers the `on_kanban_worker_exited` lifecycle hook via `_kb._fire_kanban_lifecycle_hook` if observers are present.
- Lifecycle hooks follow a specific design basis (RFC #58548) and are best-effort, meaning broken callbacks won't break dispatch.

## Concepts
- worker crash detection
- lifecycle hooks
- task reclamation
- sqlite3 connection management
- rate limiting

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
