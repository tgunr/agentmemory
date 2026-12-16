---
type: Search
title: Search for add_column_if_missing definition
description: Locating SQLite utility function in hermes_cli
resource: agentmemory://observation/obs_mwur9gak_0a57d726416b
tags: ["SQLite utility", "schema migration", "sqlite3.Connection", "search"]
timestamp: 2026-11-24T13:53:40.796604+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 3
confidence: 1
---
# Summary

The search identified the exact location and signature of the 'add_column_if_missing' utility function. This allows for subsequent inspection or modification of the SQLite schema migration logic.

## Facts
- Function 'add_column_if_missing' found in sqlite_util.py
- Function signature: def add_column_if_missing(conn: sqlite3.Connection, table: str, column: str, ddl: str) -> bool:
- Located at line 82 of sqlite_util.py

## Concepts
- SQLite utility
- schema migration
- sqlite3.Connection

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/sqlite_util.py`

_Importance: 3 · Confidence: 1_
