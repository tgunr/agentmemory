---
type: CommandRun
title: Hermes state DB messages table inspection
description: Queried ~/.hermes/profiles/worker/state.db via Python sqlite3
resource: agentmemory://observation/obs_muxu9sg1_034d098e33cb
tags: ["SQLite database inspection", "Hermes message schema", "worker state persistence", "commandrun"]
timestamp: 2026-10-07T08:21:49.247653+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

A Python one-liner opened the SQLite database at ~/.hermes/profiles/worker/state.db and printed the messages table schema plus the three most recent rows by rowid. The schema reveals a wide table supporting message content, tool calls, reasoning traces, platform message IDs, compression state, and display metadata. All recent rows are from a single session roughly 4.5 days before the query time, indicating the inspection checked message history structure and recency.

## Facts
- messages table has 26 columns: id, session_id, role, content, tool_call_id, tool_calls, tool_name, effect_disposition, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, _compressed_summary, active, compacted, api_content, display_kind, display_metadata, display_identity, display_order, message_uid, absorbed_message_uids, tool_call_uids, tool_call_uid
- Most recent 3 messages all belong to session_id 20261002_134144_82615e with timestamps around 1790966813-1790966820
- Current epoch time during query was 1791361309.228349

## Concepts
- SQLite database inspection
- Hermes message schema
- worker state persistence

## Files
- `~/.hermes/profiles/worker/state.db`

_Importance: 3 · Confidence: 1_
