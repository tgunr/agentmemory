---
type: CommandRun
title: Database Migration: cc profile to global state
description: Migrating session and message data between SQLite databases
resource: agentmemory://observation/obs_mxmwjc6q_c108c2993d3a
tags: ["sqlite migration", "database schema mapping", "data synchronization", "commandrun"]
timestamp: 2026-12-14T06:38:53.042609+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

A Python script was executed to migrate session and message history from a specific user profile (cc) to the main Hermes state database. The script intelligently handled schema mapping and ensured session titles remained unique in the target database.

## Facts
- Source database: ~/.hermes/profiles/cc/state.db
- Target database: ~/.hermes/state.db
- Migrated 103 sessions and 5678 messages
- Handled title collisions by appending suffixes
- 1 session skipped due to ID collision

## Concepts
- sqlite migration
- database schema mapping
- data synchronization

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/state.db`
- `/tmp/migrate_cc.py`

_Importance: 7 · Confidence: 1_
