---
type: CommandRun
title: Query session database for specific error message
description: Searching SQLite database for "turboquant model 14B is not responding"
resource: agentmemory://observation/obs_mtbd8jgu_e105da147168
tags: ["SQLite database", "error pattern matching", "model latency/responsiveness", "turboquant model 14B", "commandrun"]
timestamp: 2026-08-27T10:14:19.270302+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The user ran a SQL query against the Hermes state database to identify sessions where the 'turboquant model 14B' failed to respond. One specific session was identified, suggesting a potential pattern of failure in that model.

## Facts
- Database location: /Users/davec/.hermes/state.db
- Found one session matching the error pattern
- Session ID: 20260826_074003_574fea
- Session Title: hello #2
- Message count in failing session: 59
- Session started at: 2026-08-26 07:40:14

## Concepts
- SQLite database
- error pattern matching
- model latency/responsiveness
- turboquant model 14B

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
