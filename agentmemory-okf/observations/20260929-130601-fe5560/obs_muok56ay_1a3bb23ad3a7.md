---
type: CommandRun
title: Extracted append_message and append_messages_batch from hermes_state_messages.py
description: grep of message persistence layer in /Users/davec/.hermes/hermes-agent/hermes_state_messages.py
resource: agentmemory://observation/obs_muok56ay_1a3bb23ad3a7
tags: ["append_message", "append_messages_batch", "write transaction guards", "message persistence", "hermes_state_messages.py", "commandrun"]
timestamp: 2026-09-30T20:28:22.182445+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A grep extracted the append_message and append_messages_batch method signatures and surrounding logic from hermes_state_messages.py. append_message writes a single message row inside a guarded write transaction and bumps session counters, while append_messages_batch inserts many messages atomically in one transaction with optional chunking. This defines the core message persistence path used by the Hermes state layer.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_state_messages.py
- append_message defined at line 380; returns int row id
- append_messages_batch defined at line 449; appends multiple messages in ONE write transaction, returns inserted count
- append_message parameters include: session_id, role, content, tool_name, tool_calls, tool_call_id, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, effect_disposition, _compressed_summary, timestamp, api_content, display_kind, display_metadata, compression_lock_holder, turn_lease_holder, turn_lease_ttl_seconds, message_uid
- append_message calls _check_transcript_write_guards, then _INSERT_MESSAGE_SQL, then _bump_session_counters inside a transaction function
- append_messages_batch supports chunk_rows to bound transaction size for large copies

## Concepts
- append_message
- append_messages_batch
- write transaction guards
- message persistence
- hermes_state_messages.py

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_messages.py`

_Importance: 5 · Confidence: 1_
