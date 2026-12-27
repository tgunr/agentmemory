---
type: discovery
title: Hermes state.db schema and row counts
description: Explored ~/.hermes/state.db tables and logs directory
resource: agentmemory://observation/obs_mxz1w5f7_4e0c986c0f36
tags: ["SQLite state database", "Hermes agent memory", "full-text search (FTS)", "discovery"]
timestamp: 2026-12-22T18:42:02.995113+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes state database to understand its schema. Found 118k messages across 1,553 sessions, with full-text search indexes and a hosted-rooms subsystem. The expected tool_calls table does not exist; tool_attempts serves that role instead.

## Facts
- Database located at ~/.hermes/state.db (SQLite)
- messages table contains 118,371 rows
- sessions table contains 1,553 rows
- No tool_calls table exists; tool_attempts table is present instead
- Full-text search tables: messages_fts and messages_fts_trigram
- Hosted rooms subsystem tables present (hosted_rooms, hosted_room_events, hosted_room_links, etc.)
- Logs directory ~/.hermes/logs contains agent.log, errors.log, gateway logs, and per-session log files

## Concepts
- SQLite state database
- Hermes agent memory
- full-text search (FTS)

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
