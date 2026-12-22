---
type: Search
title: Located dispatch and daemon functions in kanban_db_dispatch.py
description: Post-tool-call observation from search_files
resource: agentmemory://observation/obs_muqjfzud_cd45fab52ea0
tags: ["Kanban task dispatch", "daemon process", "SQLite reconciliation", "search"]
timestamp: 2026-10-02T05:44:19.762137+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A pattern search in kanban_db_dispatch.py surfaced three core functions for the Kanban dispatch system: reconcile_orphaned_running (SQLite-based orphan task reconciliation at line 845), dispatch_once (line 1953), and run_daemon (line 3018). These represent the key entry points for task dispatch orchestration and daemon execution.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py for def detect_orphan, def run_daemon, def dispatch_once, def reconcile
- Found 3 matches total
- Line 845: def reconcile_orphaned_running(conn: sqlite3.Connection) -> list[str]:
- Line 1953: def dispatch_once(
- Line 3018: def run_daemon(

## Concepts
- Kanban task dispatch
- daemon process
- SQLite reconciliation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
