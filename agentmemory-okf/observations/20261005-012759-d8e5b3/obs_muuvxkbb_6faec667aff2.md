---
type: CommandRun
title: SQLite analytics on Hermes state database
description: Ran three queries against ~/.hermes/state.db to analyze message injection and session patterns over 30 days
resource: agentmemory://observation/obs_muuvxkbb_6faec667aff2
tags: ["sqlite3", "state database analytics", "context compaction", "async delegation", "out-of-band messages", "commandrun"]
timestamp: 2026-10-05T06:44:59.540970+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed Python code using hermes_tools.terminal to run sqlite3 queries against the Hermes state database. The first two queries succeeded, showing that injected system messages (compaction, delegation, OOB) make up a significant portion of recent user-role messages. The third query failed due to shell quoting/escaping issues in the embedded SQL string.

## Facts
- 60 user messages in the last 30 days referenced a session ID containing an 8-digit timestamp
- 2992 total user messages in the last 30 days across desktop/TUI sessions
- 709 user messages contained 'CONTEXT COMPACTION', 48 contained 'ASYNC DELEGATION', 68 contained 'OUT-OF-BAND' (injected system messages)
- Third query (interactive session length histogram) failed with bash error: unexpected EOF while looking for matching `"'`
- Database path: ~/.hermes/state.db, tables: messages, sessions
- Queries used strftime('%s','now')-30*86400 to bound analysis to last 30 days

## Concepts
- sqlite3
- state database analytics
- context compaction
- async delegation
- out-of-band messages

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
