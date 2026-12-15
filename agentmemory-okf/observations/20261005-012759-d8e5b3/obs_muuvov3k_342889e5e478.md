---
type: CommandRun
title: List SQLite tables in state database
description: Inspecting ~/.hermes/state.db schema
resource: agentmemory://observation/obs_muuvov3k_342889e5e478
tags: ["SQLite schema", "Full-text search (FTS)", "state management", "database inspection", "commandrun"]
timestamp: 2026-10-05T06:38:13.613556+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The user inspected the schema of the Hermes state database to understand its structure. The database manages complex states including room policies, message indexing, and gateway routing.

## Facts
- Database location: ~/.hermes/state.db
- Contains tables for hosted rooms, messages (including FTS), sessions, and gateway state
- Full-text search (FTS) implementation exists for messages via messages_fts series

## Concepts
- SQLite schema
- Full-text search (FTS)
- state management
- database inspection

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
