---
type: CommandRun
title: Mapped message.start event emissions across tui_gateway
description: grep search for message.start and _emit usages plus directory listing
resource: agentmemory://observation/obs_mun0bd7u_9a2172cd7d69
tags: ["event emission", "message.start event", "_emit helper", "commandrun"]
timestamp: 2026-09-29T18:25:32.585123+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran a Python script that grepped the tui_gateway package for message.start and _emit/emit_event references and listed all .py files. This maps where the message.start turn-streaming event is emitted and where the central _emit helper lives, useful for understanding event flow in the TUI gateway.

## Facts
- message.start is emitted in session_notifications.py (lines 162, 166, 294), agent_callbacks.py (line 56), prompt_turn.py (lines 420, 1080), and session_auto_continue.py (line 127)
- _emit(event, sid, payload) is defined in server.py line 671; related helpers include _emit_approval_request (line 782) and _emit_session_info_for_session (line 2337)
- The message.start event contract is declared in contracts/events.py line 107 with doc "A turn began streaming; no payload."
- Directory listing returned 49 .py files in tui_gateway including server.py, prompt_turn.py, session_notifications.py, session_auto_continue.py, agent_callbacks.py
- Search produced SyntaxWarnings for invalid escape sequences in grep patterns ("." and "|") but exit code was 0

## Concepts
- event emission
- message.start event
- _emit helper

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_auto_continue.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
