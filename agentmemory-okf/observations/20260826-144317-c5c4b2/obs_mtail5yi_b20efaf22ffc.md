---
type: CommandRun
title: Attempted FTS rebuild and session verification
description: Python script execution to repair SQLite Full-Text Search
resource: agentmemory://observation/obs_mtail5yi_b20efaf22ffc
tags: ["SQLite FTS (Full-Text Search)", "FTS trigram", "Database integrity verification", "sqlite3", "commandrun"]
timestamp: 2026-08-26T19:56:20.200650+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

The user attempted to run a Python script to rebuild the SQLite FTS indexes and verify the integrity of a specific session's message count and usage rows. The process was interrupted before completion, so the verification results were not captured.

## Facts
- Target database located at ~/.hermes/profiles/ai/state.db
- Session ID being verified: 20260826_095759_48b148
- Script attempted to trigger FTS rebuild via 'rebuild' command in messages_fts and messages_fts_trigram
- Execution was interrupted by user/system (exit code 130)

## Concepts
- SQLite FTS (Full-Text Search)
- FTS trigram
- Database integrity verification
- sqlite3

## Files
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
