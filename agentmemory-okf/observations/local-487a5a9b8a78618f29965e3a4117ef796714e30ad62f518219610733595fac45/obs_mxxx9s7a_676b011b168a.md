---
type: CommandRun
title: Queried message history from Hermes state database
description: Ran sqlite3 SELECT on ~/.hermes/state.db for session local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
resource: agentmemory://observation/obs_mxxx9s7a_676b011b168a
tags: ["sqlite3", "message history", "session query", "commandrun"]
timestamp: 2026-12-21T23:44:54.790624+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal command queried the local Hermes SQLite state database to retrieve the first 5 messages of a specific conversation session. The results show a sequence starting with a user message, followed by an assistant message, then three tool messages, all within about one minute on December 12, 2026. This demonstrates how message history is stored and retrieved from the local state database.

## Facts
- Command: sqlite3 -separator ' | ' ~/.hermes/state.db "SELECT id, session_id, datetime(timestamp,'unixepoch','localtime'), role FROM messages WHERE session_id='local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4' ORDER BY timestamp LIMIT 5;"
- Returned 5 messages: ids 252349-252353 with roles user, assistant, tool, tool, tool
- Timestamps converted from unix epoch to local time: 2026-12-12 14:33:26 through 14:34:30
- Exit code 0, no error; duration 125 ms

## Concepts
- sqlite3
- message history
- session query

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
