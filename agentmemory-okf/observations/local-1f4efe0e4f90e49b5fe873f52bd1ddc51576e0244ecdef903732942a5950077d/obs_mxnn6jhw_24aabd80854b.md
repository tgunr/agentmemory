---
type: CommandRun
title: Query session model usage via SQLite
description: Executing SQL query against local state database
resource: agentmemory://observation/obs_mxnn6jhw_24aabd80854b
tags: ["SQLite", "token usage tracking", "session management", "commandrun"]
timestamp: 2026-12-14T19:04:45.620718+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The agent queried the local Hermes state database to retrieve usage metrics for the current session. This provides visibility into token consumption and model performance for the subq-savant-1.4 model.

## Facts
- Command: sqlite3 -readonly ~/.hermes/state.db
- Model used: subquadratic/subq-savant-1.4
- API call count for session: 18
- Input tokens: 44636
- Output tokens: 4515
- Last seen timestamp: 1797275085.53651

## Concepts
- SQLite
- token usage tracking
- session management

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
