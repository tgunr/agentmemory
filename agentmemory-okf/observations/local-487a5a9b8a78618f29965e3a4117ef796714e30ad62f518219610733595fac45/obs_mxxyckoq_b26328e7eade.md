---
type: CommandRun
title: Count messages in Hermes state DB for a date range
description: SQLite query against ~/.hermes/state.db returning 1647 rows
resource: agentmemory://observation/obs_mxxyckoq_b26328e7eade
tags: ["SQLite", "message count query", "timestamp epoch filtering", "sqlite3 CLI", "commandrun"]
timestamp: 2026-12-22T00:15:04.634912+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command queried the Hermes SQLite state database to count messages stored between 2026-12-18 10:00:00 and 2026-12-19 12:00:00. The query succeeded and returned a count of 1647. This establishes the message volume for that period and confirms the messages table uses unix epoch timestamps.

## Facts
- Ran sqlite3 on ~/.hermes/state.db
- Query: SELECT count(*) FROM messages WHERE timestamp BETWEEN strftime('%s','2026-12-18 10:00:00') AND strftime('%s','2026-12-19 12:00:00');
- Result: 1647 messages, exit code 0
- Command used epoch/strftime conversion to compare unix timestamps

## Concepts
- SQLite
- message count query
- timestamp epoch filtering
- sqlite3 CLI

## Files
- `~/.hermes/state.db`

_Importance: 2 · Confidence: 1_
