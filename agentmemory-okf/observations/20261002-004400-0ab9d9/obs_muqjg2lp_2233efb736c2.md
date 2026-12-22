---
type: Search
title: Found reconcile_orphaned_running references across 2 files
description: search_files for pattern "reconcile_orphaned_running" in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muqjg2lp_2233efb736c2
tags: ["sqlite3", "orphaned running card reconciliation", "kanban card state", "search"]
timestamp: 2026-10-02T05:44:23.338092+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

A search for "reconcile_orphaned_running" returned 11 matches across two files. The core implementation is a SQLite-backed function in hermes_cli/kanban_db_dispatch.py that returns a list of reconciled orphan card IDs, invoked at line 2197. A dedicated test file in tests/gateway/test_kanban_reconcile_orphans.py exercises the function with assertions on returned zombie card IDs.

## Facts
- 11 total matches found across 2 files
- Function defined in hermes_cli/kanban_db_dispatch.py at line 845: def reconcile_orphaned_running(conn: sqlite3.Connection) -> list[str]
- Function is called at line 2197 in kanban_db_dispatch.py to reconcile orphaned running cards
- Docstring at line 109 in kanban_db_dispatch.py references running cards requeued by reconcile_orphaned_running
- Tests live in tests/gateway/test_kanban_reconcile_orphans.py with 7 call sites verifying returned orphan card IDs

## Concepts
- sqlite3
- orphaned running card reconciliation
- kanban card state

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_kanban_reconcile_orphans.py`

_Importance: 5 · Confidence: 1_
