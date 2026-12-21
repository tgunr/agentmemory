---
type: FileRead
title: Read _run_prompt_submit in prompt_turn.py
description: Lines 1039–1138 of the TUI gateway prompt submission handler
resource: agentmemory://observation/obs_mun02jtd_64e8928fa166
tags: ["prompt submission pipeline", "session persistence and DB row binding", "turn lifecycle and _TurnRun", "TUI gateway observability logging", "ContextVar transport binding", "notification muting", "fileread"]
timestamp: 2026-09-29T18:18:41.227547+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The read covers the core prompt dispatch path in the Hermes TUI gateway, showing how a submitted prompt is admitted, muted, logged for observability, and turned into an agent execution. This matters because synthesized turns (crash auto-continue, queued-prompt drain, wake-ups) bypass prompt.submit persistence and depend on explicit session-row binding to avoid anonymous session creation (#111999).

## Facts
- Reads /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py lines 1039–1138, defining _run_prompt_submit(rid, sid, session, text, display_kind, display_metadata, image_paths, queued_prompt_generation, terminal_callback, turn_author) which returns bool.
- Calls _ensure_session_db_row(session) first to bind the session's session_key/real source row before the turn writes; logs a warning "prompt dispatch: session store unavailable ... this turn may not persist" if it returns False.
- Calls _admit_prompt_turn(sid, session, text, image_paths, queued_prompt_generation, display_kind, display_metadata); returns (images, agent) or None, and returns False when admission fails.
- Wraps execution in _session_profile_runtime_scope(session), reads notification_config_snapshot(), and computes muted via diagnostic_turn_muted(display_metadata, "tui", notification_config); muted turns set display_kind="hidden".
- Logs a single INFO "tui prompt accepted: ui_session=%s session_key=%s agent_session_id=%s kind=%s chars=%s images=%d" tying UI session id, gateway session_key, and agent session_id together; comments cite observability issue #86647 and state no prompt content is logged.
- If not muted, emits "message.start" with sid, then defines run_body() which binds transport via bind_transport(session.get("transport")) and rebinds runtime_session_ because RPC-dispatcher ContextVars do not follow onto the thread.
- run_body creates _TurnRun(session["agent"], session.pop("one_turn_model_restore", None), terminal_callback, receipt_committed=terminal_callback is None), records a turn marker via _record_turn_marker with auto_continue and notification_category, then calls _prepare_turn_input(sid, session, st, text, images).
- Output is truncated at the prepared-is-None branch where terminal_callback/receipt_attempted handling begins.

## Concepts
- prompt submission pipeline
- session persistence and DB row binding
- turn lifecycle and _TurnRun
- TUI gateway observability logging
- ContextVar transport binding
- notification muting

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 3 · Confidence: 1_
