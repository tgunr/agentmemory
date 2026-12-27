---
type: Error
title: SQLite query failed: missing updated_at column in sessions table
description: Terminal command querying Hermes state database returned exit code 1
resource: agentmemory://observation/obs_mxykr7yo_353025dc228f
tags: ["sqlite3", "database schema mismatch", "Hermes state database", "terminal command execution", "error"]
timestamp: 2026-12-22T10:42:19.536602+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command ran a Python sqlite3 script against /home/davec/.hermes/state.db to list recent sessions ordered by updated_at. The query failed with sqlite3.OperationalError because the sessions table has no column named updated_at, causing exit code 1. The execution had been auto-approved under a prior 'always' approval for heredoc script execution.

## Facts
- Tool: terminal, duration 1096ms, status error, exit code 1
- Command: cd /home/davec/.hermes || exit; python3 heredoc querying sqlite3 state.db
- SQL query: select id, title, updated_at from sessions order by updated_at desc limit 8
- Error: sqlite3.OperationalError: no such column: updated_at
- Database path: /home/davec/.hermes/state.db
- Command was auto-approved via saved 'always' approval for heredoc script execution

## Concepts
- sqlite3
- database schema mismatch
- Hermes state database
- terminal command execution

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
