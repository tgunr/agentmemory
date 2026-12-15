---
type: Search
title: Search for message handling and appending logic
description: Exploring message persistence implementation in hermes_state_messages.py
resource: agentmemory://observation/obs_mvuh8wjr_b32dc92200b9
tags: ["message persistence", "database transactions", "session lineage", "message appending", "search"]
timestamp: 2026-10-30T04:33:36.707185+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The user performed a grep search to identify how messages are appended and managed within the state. This discovered the primary API for message manipulation in hermes_state_messages.py and verified its usage in existing tests.

## Facts
- tests/tui_gateway/test_session_list_lineage_rpc.py uses db.append_message for session lineage tests.
- hermes_state_messages.py contains the core message management logic.
- Key methods found in hermes_state_messages.py: append_message, append_messages_batch, _insert_message_rows, replace_messages, and get_message_role.
- The system handles message transactions, reactions, and lineage via _carry_parent_timestamps.

## Concepts
- message persistence
- database transactions
- session lineage
- message appending

## Files
- `tests/tui_gateway/test_session_list_lineage_rpc.py`
- `hermes_state_messages.py`

_Importance: 5 · Confidence: 1_
