---
type: CommandRun
title: Inspected Hermes state DB schema and profile session directories
description: sqlite3 query plus Python glob over ~/.hermes/profiles
resource: agentmemory://observation/obs_muxu82qb_13996a3fd7c2
tags: ["SQLite database schema", "full-text search (FTS) trigram indexes", "Hermes state database", "profiles sessions directory", "commandrun"]
timestamp: 2026-10-07T08:20:29.266227+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

Ran a sqlite3 schema query against ~/.hermes/state.db to find session- and message-related tables, then used Python to enumerate profile session directories. The investigation revealed the Hermes database schema including sessions/messages core tables and FTS trigram indexes, plus seven profile directories that each contain their own sessions folder, indicating a multi-profile architecture for storing conversation state.

## Facts
- Database at ~/.hermes/state.db contains tables: sessions, messages, session_model_usage, session_turn_leases
- Full-text search tables exist for messages: messages_fts and messages_fts_trigram (data, idx, docsize, config variants)
- Profile session directories found under ~/.hermes/profiles/*/sessions for: default, ai, designer, cc, worker, ollama, systems
- User home is /Users/davec on macOS

## Concepts
- SQLite database schema
- full-text search (FTS) trigram indexes
- Hermes state database
- profiles sessions directory

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/sessions`
- `~/.hermes/profiles/ai/sessions`
- `~/.hermes/profiles/designer/sessions`
- `~/.hermes/profiles/cc/sessions`
- `~/.hermes/profiles/worker/sessions`
- `~/.hermes/profiles/ollama/sessions`
- `~/.hermes/profiles/systems/sessions`

_Importance: 5 · Confidence: 1_
