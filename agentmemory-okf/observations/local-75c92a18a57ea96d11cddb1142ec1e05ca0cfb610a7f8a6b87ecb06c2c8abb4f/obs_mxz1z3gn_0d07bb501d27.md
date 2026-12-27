---
type: CommandRun
title: SQLite schema query failed: missing created_at column in sessions table
description: Post-tool-call observation from terminal executing Python against ~/.hermes state databases
resource: agentmemory://observation/obs_mxz1z3gn_0d07bb501d27
tags: ["SQLite database schema", "session state management", "Python heredoc execution", "commandrun"]
timestamp: 2026-12-22T18:44:20.423287+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python script run via terminal heredoc tried to inspect session metadata from several SQLite databases under ~/.hermes but failed because the sessions table lacks a created_at column. The command exited with code 1 and was flagged as an error, though it had been auto-approved by a saved user preference. This reveals a schema mismatch between the assumed and actual database structure.

## Facts
- Tool: terminal; command attempted to query sessions table across multiple state.db paths under ~/.hermes
- Error: sqlite3.OperationalError: no such column: created_at; exit code 1; status error
- Paths queried: state.db, profiles/default/state.db, profiles/systems/state.db, profiles/ctc/state.db
- Command was auto-approved via a previously saved 'always' approval for heredoc script execution
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- SQLite database schema
- session state management
- Python heredoc execution

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 5 · Confidence: 1_
