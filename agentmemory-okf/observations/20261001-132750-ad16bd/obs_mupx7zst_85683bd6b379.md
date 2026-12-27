---
type: discovery
title: Inspected hermes_cli.projects_db.open_db API
description: Python code execution printing function signature and docstring
resource: agentmemory://observation/obs_mupx7zst_85683bd6b379
tags: ["SQLite database connection management", "WAL journal mode", "apply_wal_with_fallback", "busy_timeout PRAGMA", "discovery"]
timestamp: 2026-10-01T19:22:14.906537+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Inspected the open_db function in hermes_cli.projects_db to understand its SQLite connection parameters and safety behavior. The function manages WAL mode through a wrapper with specific invariants, and busy timeout is applied both at connect time and as a PRAGMA. This matters because raw PRAGMA journal_mode=WAL bypasses the safety gates, and shared-DB initialization on Windows can ignore the busy timeout.

## Facts
- Function: hermes_cli.projects_db.open_db(path: 'Path | str', *, db_label: 'str', busy_timeout_ms: 'int' = 5000, wal: 'bool' = True, foreign_keys: 'bool' = False, synchronous_full: 'bool' = False, row_factory=sqlite3.Row, check_same_thread: 'bool' = True, wal_lock_retries: 'int' = 1, initialize: 'Callable[[sqlite3.Connection], None] | None' = None) -> 'sqlite3.Connection'
- Opens path (parent created), applies PRAGMA set, runs initialize callback; connection closed if anything raises
- busy_timeout_ms is passed both as connect(timeout=) and as explicit PRAGMA so it is observable
- wal=True routes through apply_wal_with_fallback, which enforces WAL-reset-bug gate, network-FS silent-refusal fallback, and never-live-downgrade invariant; raw PRAGMA journal_mode=WAL bypasses all three
- Only transient 'database is locked' from the WAL pragma is retried via wal_lock_retries; first opener of a shared DB can ignore busy timeout, notably on Windows
- Module path inspected: /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py

## Concepts
- SQLite database connection management
- WAL journal mode
- apply_wal_with_fallback
- busy_timeout PRAGMA

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
