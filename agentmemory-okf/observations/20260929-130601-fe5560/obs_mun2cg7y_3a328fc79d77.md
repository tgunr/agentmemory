---
type: CommandRun
title: Trace Hermes TUI message emission flow
description: Inspected prompt_turn.py, server.py, and session_history.py for event emission paths.
resource: agentmemory://observation/obs_mun2cg7y_3a328fc79d77
tags: ["Hermes TUI gateway", "Python event emission", "JSON event frames", "message streaming lifecycle", "transport ContextVar rebinding", "approval request redaction", "commandrun"]
timestamp: 2026-09-29T19:22:22.361742+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A code inspection traced how the Hermes TUI gateway emits message.start, message.delta, message.interim, and message.complete events, and how server.py frames and delivers them through JSON sinks. The findings clarify event sequencing, interim-text handling, and post-turn state publication relevant to debugging UI streaming and desktop cards.

## Facts
- In tui_gateway/prompt_turn.py, message.start is emitted at line 420 before _run_prompt_submit and again at line 1080.
- message.delta is emitted at line 701 with sid and payload; message.complete is emitted at line 1109 with sid and payload.
- An interim assistant callback at lines 705-710 emits message.interim with text and already_streamed unless agent._mute_notification_reply is true, and is assigned only when _load_interim_assistant_messages() is true.
- After message.complete, goal followup and, for complete status, _after_complete_turn run; goal judge/loop tick mutations happen after message.complete, and _publish_session_control_snapshot is called so the Desktop card does not paint the pre-judge turn count.
- In run_body lines 1082-1085, transport is rebound with bind_transport(session.get("transport")) because RPC-dispatcher ContextVars do not follow onto the thread; delegate_task captures transport as authority.
- In tui_gateway/server.py, _emit at line 671 checks event_presentation_muted(event, sid) from agent.notification_presentation, returns False when muted, and otherwise calls write_json(_event_frame(event, sid, payload)).
- server.py lines 680-681 bind sinks to write_json, _emit, and _session_client_answers_requests for server requests.
- _emit_approval_request at line 782 sends an approval server request with the command redacted; resolution is owned by tools.approval queue and cancellation uses request.cancel.
- The requested session_history.py excerpt from lines 290-360 for _start_inflight_turn was not visible because the tool output was truncated.

## Concepts
- Hermes TUI gateway
- Python event emission
- JSON event frames
- message streaming lifecycle
- transport ContextVar rebinding
- approval request redaction

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_history.py`

_Importance: 4 · Confidence: 1_
