---
type: discovery
title: Skill Discovery: session-transfer
description: Manual session migration between Hermes profiles
resource: agentmemory://observation/obs_mt9yqw8f_49b693c826c1
tags: ["SQLite session migration", "Hermes profile management", "FTS5 index rebuilding", "SessionDB API", "discovery"]
timestamp: 2026-08-26T10:40:55.212640+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'session-transfer' skill, which provides a programmatic way to move individual conversation sessions between different Hermes profiles. This is necessary because the native CLI lacks a direct session import feature.

## Facts
- Serves as a workaround for missing `hermes sessions import` command (GitHub issue #8650).
- Global database location: `~/.hermes/state.db`
- Named profile database location: `~/.hermes/profiles/<name>/state.db`
- Uses SQLite and SessionDB API for manual session and message movement.
- Requires rebuilding FTS5 indexes after manual inserts via `session_search`.

## Concepts
- SQLite session migration
- Hermes profile management
- FTS5 index rebuilding
- SessionDB API

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
