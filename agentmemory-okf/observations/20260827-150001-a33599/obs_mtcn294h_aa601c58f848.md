---
type: CommandRun
title: Python SQLite active-session query failed on sqliteite import
description: Terminal script intended to list active Hermes sessions across three state databases
resource: agentmemory://observation/obs_mtcn294h_aa601c58f848
tags: ["Python", "SQLite", "Hermes session state", "active session query", "sqliteite import error", "commandrun"]
timestamp: 2026-08-28T07:37:08.243164+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 2
confidence: 1
---
# Summary

A terminal Python script tried to inspect active sessions across three Hermes SQLite state databases by querying rows where ended_at IS NULL, ordered by started_at DESC. It failed immediately because it imported a nonexistent module named sqliteite instead of the standard sqlite3 module. No database rows were read or modified.

## Facts
- The command was a Python heredoc run through the terminal tool.
- It attempted to import sqliteite, causing ModuleNotFoundError: No module named 'sqliteite' at line 1.
- The intended script defined show_active to connect to a SQLite path and query sessions for id, title, and started_at where ended_at IS NULL, ordered by started_at DESC.
- Target databases were ~/.hermes/state.db for default, ~/.hermes/profiles/ai/state.db for ai, and ~/.hermes/profiles/cc/state.db for cc.
- The tool output reported exit_code 0 and error null despite the traceback.

## Concepts
- Python
- SQLite
- Hermes session state
- active session query
- sqliteite import error

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/cc/state.db`

_Importance: 2 · Confidence: 1_
