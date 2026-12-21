---
type: FileRead
title: Session routing metadata inheritance for compression forks
description: hermes_state.py lines 6060-6115: inheriting gateway peer keys from parent sessions
resource: agentmemory://observation/obs_mti6canx_210e5a342b5c
tags: ["session routing metadata inheritance", "compression fork", "gateway peer recovery", "SQL COALESCE subquery", "fileread"]
timestamp: 2026-09-01T04:35:40.408871+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

Read a section of hermes_state.py showing belt-and-suspenders logic that inherits gateway routing metadata from parent sessions at child creation time, but only for compression forks where the parent already ended with end_reason='compression'. This prevents peer recovery failures after hard crashes between child creation and gateway peer write. Subagent/delegate children are excluded to avoid repointing gateway traffic into subagent sessions.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/hermes_state.py, offset 6060, limit 130
- SQL UPDATE copies user_id, session_key, chat_id, chat_type, thread_id, display_name, origin_json from parent session via COALESCE subqueries
- Inheritance applies only when parent_session_id IS NOT NULL and parent end_reason = 'compression'
- Comment references issue #59527 and commit d5b4879d4 regarding gateway re-recording peer on child after rotation
- Delegate/subagent children are explicitly excluded from inheriting routing keys to prevent repointing gateway traffic
- Following the UPDATE, create_session calls _insert_session_row and record_gateway_session_peer method begins

## Concepts
- session routing metadata inheritance
- compression fork
- gateway peer recovery
- SQL COALESCE subquery

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 3 · Confidence: 1_
