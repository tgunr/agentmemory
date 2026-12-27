---
type: CommandRun
title: Hermes SQLite state database schema inspection
description: Compared messages and tool_attempts tables across state.db and profiles/default/state.db
resource: agentmemory://observation/obs_mxz1wilh_0875c672cbf9
tags: ["SQLite schema inspection", "Hermes state database", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T18:42:20.069673+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the SQLite schema of two Hermes state databases to compare their table structures. The main state.db has an expanded messages schema including compression and message UID columns not present in profiles/default/state.db, while the latter's tool_attempts table returned no columns.

## Facts
- Command executed in ~/.hermes using python3 sqlite3 to print pragma table_info for messages and tool_attempts tables
- state.db messages table columns: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, active, compacted, effect_disposition, api_content, display_kind, display_metadata, _compressed_summary, display_identity, display_order, message_uid, absorbed_message_uids, tool_call_uids, tool_call_uid
- state.db tool_attempts table columns: request_row, call_uid, attempt_uid
- profiles/default/state.db messages table lacks _compressed_summary, display_identity, display_order, message_uid, absorbed_message_uids, tool_call_uids, tool_call_uid columns present in state.db
- profiles/default/state.db tool_attempts table returned no columns
- Command was auto-approved by a saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- SQLite schema inspection
- Hermes state database
- terminal command execution

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`

_Importance: 5 · Confidence: 1_
