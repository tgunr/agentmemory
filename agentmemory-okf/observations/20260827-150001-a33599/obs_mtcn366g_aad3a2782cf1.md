---
type: Search
title: Search session context and active session handling in hermes-agent
description: Search of *.py files in /Users/davec/.hermes/hermes-agent for session ID and session-context helpers
resource: agentmemory://observation/obs_mtcn366g_aad3a2782cf1
tags: ["Python threading.local session context", "session ID lifecycle and rotation", "gateway session context", "active session history rewind/undo/compress", "agent turn lease", "log correlation", "search"]
timestamp: 2026-08-28T07:37:51.108915+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

A code search located session-ID and session-context handling across hermes-agent's logging, TUI gateway, and agent runtime code. The results show multiple mechanisms for tracking the active session, carrying context during session transitions, rebinding logging/gateway state, and guarding active-session operations. This helps trace session lifecycle behavior and logging correlation.

## Facts
- Search returned 40 matches across three Python files in /Users/davec/.hermes/hermes-agent.
- hermes_logging.py stores session ID in threading.local via _session_context; set_session_context(session_id) and clear_session_context() set/reset _session_context.session_id, and logging reads it with getattr(_session_context, "session_id", None).
- tui_gateway/methods_tools.py returns error 4001 "no active session" for several operations and calls _rewind_active_session_history for rewind/undo/compress flows.
- run_agent.py imports get_session_env from gateway.session_context and references carry_over_new_session_context(old_session_id, target_session_id) for context engine carry-over.
- run_agent.py binds current_session_id from self.session_id for flush tracking via _flushed_db_message_session_id and uses _active_session_turn_lease_holder with _active_session_turn_lease_ttl_seconds (300.0 default).
- During session rotation run_agent.py calls set_session_context(self.session_id) from hermes_logging and may call set_current_session_id(self.session_id) from gateway.session_context so logs and gateway state use the new session.

## Concepts
- Python threading.local session context
- session ID lifecycle and rotation
- gateway session context
- active session history rewind/undo/compress
- agent turn lease
- log correlation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_logging.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`

_Importance: 5 · Confidence: 1_
