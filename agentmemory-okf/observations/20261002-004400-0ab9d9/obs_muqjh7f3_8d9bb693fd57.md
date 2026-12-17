---
type: Search
title: Search for dead worker reclamation logic
description: Locating _reclaim_dead_workers function in kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjh7f3_8d9bb693fd57
tags: ["sqlite3 connection management", "worker reclamation", "error recovery", "kanban database dispatch", "search"]
timestamp: 2026-10-02T05:45:16.237031+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

The search successfully located the definition of the _reclaim_dead_workers function. This function appears to be responsible for cleaning up or handling worker processes that have crashed, returning a _CrashSweep type.

## Facts
- Function name: _reclaim_dead_workers
- Location: line 1146 of /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Signature: def _reclaim_dead_workers(conn: sqlite3.Connection, board: Optional[str] = None) -> _CrashSweep:

## Concepts
- sqlite3 connection management
- worker reclamation
- error recovery
- kanban database dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
