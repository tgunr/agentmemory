---
type: CommandRun
title: Query SQLite state database
description: Counting distinct sessions matching specific keywords
resource: agentmemory://observation/obs_mti6srle_f458c53eb1c6
tags: ["SQLite", "Full-Text Search (FTS)", "Relational Join", "commandrun"]
timestamp: 2026-09-01T04:48:28.847623+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

The system executed a SQL query to count how many unique user sessions contained messages related to 'ollama' or 'lm studio'. This provides insight into the prevalence of these specific topics within the stored message history.

## Facts
- Database located at ~/.hermes/state.db
- Query used full-text search (FTS) on messages_fts joined with messages table
- Search keywords: 'ollama lm studio'
- Result: 40 distinct session_ids found

## Concepts
- SQLite
- Full-Text Search (FTS)
- Relational Join

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
