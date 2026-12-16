---
type: CommandRun
title: Inspect Hermes database files
description: Checking existence and locks of projects.db
resource: agentmemory://observation/obs_mvwjjksu_1798d1a812db
tags: ["SQLite WAL mode", "file locking", "Hermes database", "commandrun"]
timestamp: 2026-10-31T15:13:26.283074+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 3
confidence: 1
---
# Summary

The user checked for the presence and locking status of the Hermes projects database. The database file exists, but no processes are currently holding locks on the main DB or the WAL file.

## Facts
- The file /Users/davec/.hermes/projects.db exists with size 45056 bytes.
- Last modified on Oct 31 07:06.
- No active file locks detected via lsof for projects.db or projects.db-wal.

## Concepts
- SQLite WAL mode
- file locking
- Hermes database

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
