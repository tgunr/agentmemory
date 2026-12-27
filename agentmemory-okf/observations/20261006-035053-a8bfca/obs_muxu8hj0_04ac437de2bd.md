---
type: CommandRun
title: Query messages FTS for imgtagplus across sessions
description: SQLite FTS search in worker state.db returned matching sessions
resource: agentmemory://observation/obs_muxu8hj0_04ac437de2bd
tags: ["SQLite FTS", "message search", "session grouping", "commandrun"]
timestamp: 2026-10-07T08:20:48.443433+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

Queried the worker profile's SQLite message store, inspected the messages schema, and ran a full-text search for "imgtagplus". The search found four sessions containing the term, with the bulk (797) concentrated in session 20261002_123436_10d91e.

## Facts
- Database: ~/.hermes/profiles/worker/state.db
- messages table has session_id TEXT NOT NULL and role TEXT NOT NULL columns
- messages_fts MATCH 'imgtagplus' returned 4 sessions
- Session 20261002_123436_10d91e had 797 matches
- Session 20261002_132242_91c134 had 143 matches
- Session 20261002_134144_82615e had 125 matches
- Session 20261002_133444_3001e0 had 8 matches

## Concepts
- SQLite FTS
- message search
- session grouping

## Files
- `~/.hermes/profiles/worker/state.db`

_Importance: 3 · Confidence: 1_
