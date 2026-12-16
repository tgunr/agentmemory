---
type: CommandRun
title: Query Hermes state database
description: Inspecting Claude session statistics in sqlite3
resource: agentmemory://observation/obs_mti6sl21_83c53ce9d5e0
tags: ["SQLite", "session management", "database auditing", "commandrun"]
timestamp: 2026-09-01T04:48:20.374363+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The user executed a multi-part SQL query against the local Hermes state database to audit the volume and history of Claude-sourced sessions and messages. This provides context on the scale of the agent's interaction history.

## Facts
- Database location: ~/.hermes/state.db
- Total Claude sessions: 282
- Session date range: 2024-05-07 to 2026-09-01
- Total Claude messages: 2442
- Sample sessions include 'Claude conversation 0176ffa3' and 'macOS User Logout Methods'

## Concepts
- SQLite
- session management
- database auditing

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
