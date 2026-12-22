---
type: CommandRun
title: Hermes session database and dump files inspected
description: Post-tool-call hook ran Python to query state.db and list session JSON dumps
resource: agentmemory://observation/obs_mxxxp8o0_56f42a0cf358
tags: ["SQLite database query", "session dump files", "Hermes state inspection", "execute_code tool", "commandrun"]
timestamp: 2026-12-21T23:56:55.968194+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A post_tool_call hook executed Python code to inspect the Hermes local state database and session dump directory. It queried /Users/davec/.hermes/state.db for sessions with "powder" in the title and listed JSON files under /Users/davec/.hermes/sessions/, revealing many request_dump files from mid-to-late December 2026. Output was truncated before showing any SQL results.

## Facts
- Tool: execute_code, task_id local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45, duration 1455ms, status ok, no error
- SQLite database path: /Users/davec/.hermes/state.db
- SQL query searched sessions table for title LIKE '%powder%' OR '%Poward%' selecting id, title, started_at, source, message_count, archived, hidden
- Glob pattern /Users/davec/.hermes/sessions/*.json* matched multiple request_dump_*.json files dated 2026-12-18 through 2026-12-21
- Tool output was truncated; visible portion lists JSON dump file paths but no SQL query results are shown

## Concepts
- SQLite database query
- session dump files
- Hermes state inspection
- execute_code tool

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/sessions/`

_Importance: 3 · Confidence: 1_
