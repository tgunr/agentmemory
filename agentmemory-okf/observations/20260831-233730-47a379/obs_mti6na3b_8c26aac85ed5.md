---
type: CommandRun
title: Queried SQLite FTS triggers in Hermes state database
description: Ran sqlite3 against ~/.hermes/state.db listing triggers containing 'fts'
resource: agentmemory://observation/obs_mti6na3b_8c26aac85ed5
tags: ["SQLite FTS triggers", "full-text search", "trigram index", "commandrun"]
timestamp: 2026-09-01T04:44:12.884987+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes SQLite state database to list all triggers whose SQL references full-text search (FTS). The result shows six triggers maintaining FTS indexes for a messages table, including standard and trigram variants for insert, delete, and update operations. This confirms the database uses SQLite FTS with trigger-based synchronization for message search indexing.

## Facts
- Command: sqlite3 ~/.hermes/state.db "SELECT name FROM sqlite_master WHERE type='trigger' AND sql LIKE '%fts%';"
- Six FTS-related triggers found: messages_fts_insert, messages_fts_delete, messages_fts_update, messages_fts_trigram_insert, messages_fts_trigram_delete, messages_fts_trigram_update
- Exit code was 0 with no error output

## Concepts
- SQLite FTS triggers
- full-text search
- trigram index

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
