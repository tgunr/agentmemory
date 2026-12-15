---
type: discovery
title: Skill Discovery: session-transfer
description: Manual session migration between Hermes profiles
resource: agentmemory://observation/obs_mtaj8oww_22330c431f5c
tags: ["session migration", "SQLite database manipulation", "Hermes profiles", "FTS5 indexing", "discovery"]
timestamp: 2026-08-26T20:14:37.852878+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

Discovered the 'session-transfer' skill which enables moving individual chat sessions between different Hermes profiles. This is necessary because the native CLI import command is currently unavailable.

## Facts
- Provides a workaround for missing `hermes sessions import` command (GitHub issue #8650).
- Uses SQLite and SessionDB API to move sessions between profiles.
- Global database location: `~/.hermes/state.db`
- Profile database location: `~/.hermes/profiles/<name>/state.db`
- Requires rebuilding FTS5 indexes after manual inserts for `session_search` to work.

## Concepts
- session migration
- SQLite database manipulation
- Hermes profiles
- FTS5 indexing

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
