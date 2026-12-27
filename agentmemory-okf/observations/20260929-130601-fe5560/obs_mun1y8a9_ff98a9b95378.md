---
type: FileRead
title: Read prompt_turn.py turn execution flow (lines 1075-1136)
description: Inspecting run_body and surrounding turn lifecycle in tui_gateway
resource: agentmemory://observation/obs_mun1y8a9_ff98a9b95378
tags: ["turn lifecycle", "agent invocation", "session management", "fileread"]
timestamp: 2026-09-29T19:11:18.892627+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read a slice of prompt_turn.py covering the core turn execution path. run_body orchestrates transport/runtime binding, agent invocation, result absorption, payload completion, and terminal cleanup, with exception handling and post-turn goal followup. The output was truncated mid-finally block.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py, lines 1075-1136+
- Shows run_body() which binds transport, creates _TurnRun, records turn marker, prepares input, invokes agent, absorbs result, completes payload, emits message.complete
- Includes exception recovery via _recover_turn_exception and finally cleanup: _finish_turn, reset transport/runtime session, clear inflight turn, release hosted room turn slot
- Goal followup and _after_complete_turn run on complete status; session control snapshot published after message.complete
- Contains redacted secret reference: runtime_session_[REDACTED_SECRET]

## Concepts
- turn lifecycle
- agent invocation
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 3 · Confidence: 1_
