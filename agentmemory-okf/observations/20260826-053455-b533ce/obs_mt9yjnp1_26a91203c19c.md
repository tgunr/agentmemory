---
type: discovery
title: Skill Discovery: session-transfer
description: Manual session migration workaround for Hermes profiles
resource: agentmemory://observation/obs_mt9yjnp1_26a91203c19c
tags: ["session migration", "SQLite database management", "FTS5 indexing", "Hermes profiles", "database schema", "discovery"]
timestamp: 2026-08-26T10:35:17.551058+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

The `session-transfer` skill provides a programmatic way to move or copy individual sessions between Hermes profiles by interacting directly with the SQLite backend. This is necessary because the CLI lacks a native import feature.

## Facts
- Serves as a workaround for the missing `hermes sessions import` command (GitHub issue #8650).
- Uses SQLite and the SessionDB API to move sessions between profiles.
- Global database location: `~/.hermes/state.db`
- Named profile database location: `~/.hermes/profiles/<name>/state.db`
- Sessions with `ended_at IS NULL` are classified as active.
- Manual inserts require rebuilding FTS5 indexes for the `session_search` tool.

## Concepts
- session migration
- SQLite database management
- FTS5 indexing
- Hermes profiles
- database schema

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/*/state.db`

_Importance: 5 · Confidence: 1_
