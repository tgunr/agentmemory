---
type: discovery
title: Hermes state.db sessions schema lacks created_at column
description: sqlite3 inspection of ~/.hermes/profiles/cc/state.db
resource: agentmemory://observation/obs_mtd7s4pl_3eb7936f34ce
tags: ["SQLite schema inspection", "sessions table", "started_at timestamp column", "discovery"]
timestamp: 2026-08-28T17:17:07.926320+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes state database sessions table schema and attempted to query recent sessions. The schema reveals the timestamp column is started_at, not created_at, causing two subsequent SELECT queries to fail with parse errors. This matters for any tooling that needs to list or filter sessions by time.

## Facts
- Database path: ~/.hermes/profiles/cc/state.db
- The sessions table has columns id, source, started_at, ended_at, cwd, message_count, tool_call_count, billing fields, git_branch, git_repo_root, profile_name, and many others
- There is NO created_at column; time-based ordering uses started_at instead
- Two queries referencing created_at failed with "no such column: created_at"
- Schema query succeeded; sessions table has FOREIGN KEY parent_session_id REFERENCES sessions(id)

## Concepts
- SQLite schema inspection
- sessions table
- started_at timestamp column

## Files
- `~/.hermes/profiles/cc/state.db`

_Importance: 4 · Confidence: 1_
