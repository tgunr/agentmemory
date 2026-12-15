---
type: Search
title: Search for FTS storage optimization and migration patterns
description: Scanning hermes_cli for 'optimize-storage' and 'v23' layout references
resource: agentmemory://observation/obs_mt4o4os6_4ada1e3d0b47
tags: ["FTS storage optimization", "compact v23 layout", "trigram layout", "database migration", "SQLite FTS", "search"]
timestamp: 2026-08-22T17:44:52.083712+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 6
confidence: 1
---
# Summary

Searched the codebase for patterns related to database storage optimization and FTS index migration. Discovered implementation details regarding the 'v23' compact layout and the 'optimize-storage' CLI command used to reclaim disk space by migrating from the legacy trigram layout.

## Facts
- The 'optimize-storage' command is intended to migrate/compact FTS (Full Text Search) indexes to the 'compact v23' layout.
- Legacy databases use a trigram layout; the new layout drops duplicate content copies and stops trigram-indexing tool output.
- The migration is a disk-heavy and long-running process requiring the gateway to be stopped.
- In `doctor.py`, the system checks for `fts_rebuild_pending` or `legacy_trigram` to advise users to run the optimization.
- In `sessions_cmd.py`, `optimize-storage` checks `db.fts_optimize_available()` to prevent redundant runs.

## Concepts
- FTS storage optimization
- compact v23 layout
- trigram layout
- database migration
- SQLite FTS

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/doctor.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/sessions_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 6 · Confidence: 1_
