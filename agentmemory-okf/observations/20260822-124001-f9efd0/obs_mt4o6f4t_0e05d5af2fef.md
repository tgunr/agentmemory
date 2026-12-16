---
type: CommandRun
title: Hermes system health and database statistics
description: Running hermes sessions stats and hermes doctor
resource: agentmemory://observation/obs_mt4o6f4t_0e05d5af2fef
tags: ["SQLite WAL mode", "Full Text Search (FTS)", "database maintenance", "trigram index", "commandrun"]
timestamp: 2026-08-22T17:46:12.891101+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

The user executed diagnostic commands to inspect the Hermes system state. The output provides critical details regarding database sizes, WAL journal modes, and FTS (Full Text Search) table presence, indicating a large-scale message history.

## Facts
- Total sessions: 121 (CLI: 2, Telegram: 3 - note: potential discrepancy with state.db count of 591)
- Total messages: 67,222
- state.db size: 576.3 MB (WAL journal mode)
- FTS tables present: messages_fts, messages_fts_trigram
- Multiple SQLite databases in WAL mode: state.db, executions.db, projects.db, verification_evidence.db

## Concepts
- SQLite WAL mode
- Full Text Search (FTS)
- database maintenance
- trigram index

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
