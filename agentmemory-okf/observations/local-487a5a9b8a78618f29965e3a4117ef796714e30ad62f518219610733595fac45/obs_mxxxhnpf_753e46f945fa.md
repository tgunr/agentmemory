---
type: CommandRun
title: Query Hermes session databases for session ID
description: execute_code via post_tool_call hook
resource: agentmemory://observation/obs_mxxxhnpf_753e46f945fa
tags: ["sqlite3", "database schema mismatch", "session query", "Hermes state DB", "commandrun"]
timestamp: 2026-12-21T23:51:02.211040+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

The agent queried two Hermes state databases for a session whose ID contains '9d73e929'. The primary database had no matching sessions, and the secondary database schema lacks the 'hidden' column, causing the query to fail. This reveals a schema mismatch between the two state database files.

## Facts
- Ran Python code invoking sqlite3 CLI on two Hermes state database files
- SQL query: SELECT id, title, datetime(started_at,'unixepoch','localtime'), archived, hidden FROM sessions WHERE id LIKE '%9d73e929%'
- /Users/davec/.hermes/state.db returned no matching rows (empty stdout)
- /Users/davec/.hermes/state.db.1.db errored: no such column: hidden
- Tool call ID: call_3c356cad3def450339e0c3fa; task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
- Command completed with exit code 0 and overall status ok

## Concepts
- sqlite3
- database schema mismatch
- session query
- Hermes state DB

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/state.db.1.db`

_Importance: 4 · Confidence: 1_
