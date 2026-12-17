---
type: discovery
title: Session Transfer Skill Documentation
description: Documentation for moving Hermes sessions between profiles
resource: agentmemory://observation/obs_muqlb10c_fa42c7d70d27
tags: ["SQLite migration", "Hermes profiles", "FTS5 indexing", "session transfer", "discovery"]
timestamp: 2026-10-02T06:36:27.224824+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

The user read the documentation for the `session-transfer` skill. This skill provides a workaround for missing CLI functionality by using Python/SQLite to migrate session data between Hermes profile databases.

## Facts
- The `hermes sessions import` CLI command is currently missing (GitHub issue #8650).
- Sessions are stored in SQLite databases: global at `~/.hermes/state.db` and named profiles at `~/.hermes/profiles/<name>/state.db`.
- Transferring a session requires manual SQL insertion of records from the `sessions` and `messages` tables.
- FTS5 indexes used by `session_search` must be rebuilt after manual database modifications.

## Concepts
- SQLite migration
- Hermes profiles
- FTS5 indexing
- session transfer

## Files
- `/Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
