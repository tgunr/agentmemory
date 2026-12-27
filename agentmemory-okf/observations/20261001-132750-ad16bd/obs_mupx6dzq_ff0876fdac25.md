---
type: CommandRun
title: Inspected Hermes state DB schema and directory state
description: Python script compared develop vs default SQLite DBs and listed project dir contents
resource: agentmemory://observation/obs_mupx6dzq_ff0876fdac25
tags: ["SQLite schema inspection", "PRAGMA table_info", "database triggers", "Hermes state database", "commandrun"]
timestamp: 2026-10-01T19:20:59.986569+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Executed Python code to inspect directory existence and compare SQLite schema between the develop profile database and the default Hermes state database. No schema differences were found in sessions or messages tables. The develop database contains FTS and display-related triggers on the messages table, and a sample session row was printed showing metadata for a kanban-sourced session using a local Qwen3 model.

## Facts
- /Users/davec/projects/Develop target directory does not exist; parent /Users/davec/projects exists with 15+ entries
- sessions and messages tables have identical columns between develop and default databases (no column differences)
- messages table columns include: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, active, compacted, effect_disposition, api_content, display_kind, display_metadata, _compressed_summary, display_identity, display_order, message_uid, absorbed_message_uids, tool_call_uids, tool_call_uid
- Develop DB has 11 triggers on messages: FTS insert/delete/update, FTS trigram insert/delete/update, display_order_insert, display_visibility_update, display_identity_update/delete, message_uid_insert
- Sample develop session row: id=20261001_123232_22677b, source=kanban, model=/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64, title="Implement PNG, SVG, and DXF classification support #2", profile_name=develop, message_count=2, end_reason=cli_close

## Concepts
- SQLite schema inspection
- PRAGMA table_info
- database triggers
- Hermes state database

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
