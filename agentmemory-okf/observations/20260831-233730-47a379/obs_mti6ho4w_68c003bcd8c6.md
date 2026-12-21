---
type: FileRead
title: Inspected hermes_state.py create_session and append_message signatures
description: Read offsets 6105 and 11055 of /Users/davec/.hermes/hermes-agent/hermes_state.py via execute_code
resource: agentmemory://observation/obs_mti6ho4w_68c003bcd8c6
tags: ["SQLite state store", "session persistence", "transcript write path", "append_message", "compression lineage", "gateway routing peer", "self-healing writes", "fileread"]
timestamp: 2026-09-01T04:39:51.147004+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 5
confidence: 1
---
# Summary

An execute_code script read two regions of hermes_state.py to capture exact Python signatures for create_session and append_message. The findings clarify transcript durability semantics and gateway routing/self-healing behavior, which matter for debugging session persistence and message storage.

## Facts
- create_session(self, session_id: str, source: str, **kwargs) -> str calls self._insert_session_row(session_id, source, **kwargs) and returns session_id.
- Session-row creation is transcript-critical: failure aborts the turn as session_persistence_failed and aborts the first flush of a new session; write uses self._execute_write(_do, patience_s=self._TRANSCRIPT_WRITE_PATIENCE_S).
- append_message signature accepts session_id, role, content=None, tool_name=None, tool_calls=None, tool_call_id=None, token_count=None, finish_reason=None, reasoning=None, reasoning_content=None, reasoning_details=None, codex_reasoning_items=None, codex_message_items=None, platform_message_id=None, observed=False, and additional truncated kwargs.
- record_gateway_session_peer persists gateway routing peer with source, user_id, session_key, chat_id, chat_type, thread_id, display_name, origin_json, include_compression_ancestors=False; None values leave existing values untouched.
- Self-healing logic (#82616): when target row missing, recorder INSERTs the full identity row so a gateway session cannot remain unroutable; referenced issues #9006 and #82616.
- include_compression_ancestors uses a recursive CTE compression_lineage to follow parent.id from the target id, keeping a logical compression lineage on one routing peer when a gateway resume moves the tip to a different lane.

## Concepts
- SQLite state store
- session persistence
- transcript write path
- append_message
- compression lineage
- gateway routing peer
- self-healing writes

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 5 · Confidence: 1_
