---
type: Search
title: Search for crashed worker detection function
description: Searching for specific function definition in kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjh0c1_1297090be4dd
tags: ["worker crash detection", "sqlite3 connection management", "error handling", "search"]
timestamp: 2026-10-02T05:45:07.044899+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

The search successfully located the definition of the function responsible for detecting crashed workers. This function takes a sqlite3 connection and an optional board name, returning a list of worker identifiers.

## Facts
- Function name: detect_crashed_workers
- Signature: def detect_crashed_workers(conn: sqlite3.Connection, board: Optional[str] = None) -> list[str]
- Location: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py at line 1296

## Concepts
- worker crash detection
- sqlite3 connection management
- error handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
