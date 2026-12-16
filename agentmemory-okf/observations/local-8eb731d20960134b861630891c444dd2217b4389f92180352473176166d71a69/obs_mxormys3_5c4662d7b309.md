---
type: CommandRun
title: Failed SQLite query on kanban.db
description: Attempting to fetch recent tasks from the Hermes database
resource: agentmemory://observation/obs_mxormys3_5c4662d7b309
tags: ["SQLite schema error", "SQL query failure", "database schema mismatch", "commandrun"]
timestamp: 2026-12-15T13:57:16.563219+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 4
confidence: 1
---
# Summary

An attempt to retrieve the 25 most recent tasks from the local kanban database failed due to a schema mismatch. The 'tasks' table lacks the 'updated_at' column used in the SELECT and ORDER BY clauses.

## Facts
- Database path: /Users/davec/.hermes/kanban.db
- Error: no such column: updated_at
- The query attempted to sort and format tasks by an 'updated_at' column that does not exist in the 'tasks' table

## Concepts
- SQLite schema error
- SQL query failure
- database schema mismatch

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_
