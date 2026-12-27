---
type: CommandRun
title: Inspected messages table schema in Hermes state DB
description: Ran sqlite3 PRAGMA table_info(messages) on /Users/davec/.hermes/state.db
resource: agentmemory://observation/obs_mun3xjor_f28678d93155
tags: ["SQLite schema inspection", "PRAGMA table_info", "messages table", "state database", "Hermes memory", "commandrun"]
timestamp: 2026-09-29T20:06:46.246119+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A terminal command queried the SQLite state database at /Users/davec/.hermes/state.db to retrieve the schema of the messages table via PRAGMA table_info. The result shows a rich message store with fields for role, content, tool calls, reasoning, platform message IDs, compaction state, and display metadata, indicating this is the backing store for a conversation/memory system.

## Facts
- The messages table has 26 columns (id 0-25)
- Key columns: id (INTEGER PK), session_id (TEXT NOT NULL), role (TEXT NOT NULL), content (TEXT), timestamp (REAL NOT NULL), active (INTEGER default 1), compacted (INTEGER default 0)
- Reasoning-related columns: reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items
- Display/compression columns: display_kind, display_metadata, _compressed_summary (INTEGER default 0), display_identity (BLOB), display_order
- Exit code was 0 with no error

## Concepts
- SQLite schema inspection
- PRAGMA table_info
- messages table
- state database
- Hermes memory

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
