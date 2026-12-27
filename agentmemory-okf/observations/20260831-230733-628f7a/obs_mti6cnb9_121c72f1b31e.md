---
type: FileRead
title: Read append_message method in hermes_state.py
description: Lines 11061-11120 of /Users/davec/.hermes/hermes-agent/hermes_state.py
resource: agentmemory://observation/obs_mti6cnb9_121c72f1b31e
tags: ["message append", "session state management", "tool calls JSON serialization", "platform_message_id", "api_content byte-fidelity sidecar", "fileread"]
timestamp: 2026-09-01T04:35:56.802533+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

Read a slice of hermes_state.py showing the append_message method, which persists messages to a session and returns the new row ID. The method handles structured fields like tool_calls, reasoning, and codex items via JSON serialization, supports external platform message IDs, and maintains byte-fidelity api_content for replay. This is core session/message storage logic in the Hermes agent state module.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_state.py, 15231 lines total, 693766 bytes
- Method append_message defined at line 11061, returns int (message row ID)
- Parameters include session_id, role, content, tool_name, tool_calls, tool_call_id, token_count, finish_reason, reasoning, api_content, display_metadata, compression_lock_holder, turn_lease_holder, turn_lease_ttl_seconds
- Increments session's message_count and tool_call_count when role is 'tool' or tool_calls is present
- platform_message_id stores external platform message ID (e.g., Telegram update_id, Yuanbao msg_id) independent of SQLite autoincrement PK
- api_content is a byte-fidelity sidecar for exact content sent to the API, handling lone surrogate scrubbing
- tool_calls accepts Python list or JSON string; JSON strings are parsed via json.loads to avoid double-encoding
- Uses helpers _encode_display_metadata and _reasoning_json_text for serialization before write transaction
- Read was truncated at line 11120; hint suggests offset=11121 to continue

## Concepts
- message append
- session state management
- tool calls JSON serialization
- platform_message_id
- api_content byte-fidelity sidecar

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 4 · Confidence: 1_
