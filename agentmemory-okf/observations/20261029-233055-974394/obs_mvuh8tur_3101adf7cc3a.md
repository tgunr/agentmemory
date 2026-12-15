---
type: CommandRun
title: Search for session and message management methods
description: Investigating session creation and messaging patterns via grep
resource: agentmemory://observation/obs_mvuh8tur_3101adf7cc3a
tags: ["session management", "session lineage", "state management", "commandrun"]
timestamp: 2026-10-30T04:33:33.216879+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The user searched for method definitions related to session and message management to understand how state is persisted and linked. This identifies the core API for session lifecycle and lineage in the hermes-agent codebase.

## Facts
- tests/tui_gateway/test_session_list_lineage_rpc.py uses db.create_session with parent_session_id support
- hermes_state_sessions.py defines create_session(session_id, source, **kwargs)
- hermes_state_sessions.py defines set_session_archived(session_id, archived, *, notify)

## Concepts
- session management
- session lineage
- state management

## Files
- `tests/tui_gateway/test_session_list_lineage_rpc.py`
- `hermes_state_sessions.py`
- `hermes_state_messages.py`

_Importance: 5 · Confidence: 1_
