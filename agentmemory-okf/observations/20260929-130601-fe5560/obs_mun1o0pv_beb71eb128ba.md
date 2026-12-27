---
type: FileRead
title: Read prompt_turn.py turn execution body (lines 1075-1136)
description: post_tool_call hook, read_file on tui_gateway/prompt_turn.py
resource: agentmemory://observation/obs_mun1o0pv_beb71eb128ba
tags: ["ContextVar rebinding", "turn execution lifecycle", "tui prompt accepted", "transport binding", "session management", "fileread"]
timestamp: 2026-09-29T19:03:22.526059+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a section of prompt_turn.py containing the run_body() function that drives a single TUI agent turn. Key architectural detail: RPC-dispatcher ContextVars do not propagate to the turn thread, so transport must be explicitly rebound before any tool can commission a child delegate. The function manages the full turn lifecycle including input preparation, agent invocation, result absorption, completion emission, error recovery, and session state cleanup under a history lock.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py
- Read offset 1075, limit 85, covering lines 1075 through approximately 1136
- Contains run_body() inner function that executes a single TUI turn
- Line 1085: rebinds transport ContextVar via bind_transport(session.get("transport")) because RPC-dispatcher ContextVars do not follow onto this thread
- Line 1086: calls runtime_session_[REDACTED_SECRET](session) with a redacted secret
- Creates _TurnRun with session["agent"], one_turn_model_restore, terminal_callback, and receipt_committed flag
- Turn pipeline: _prepare_turn_input → _invoke_agent → _absorb_turn_result → _complete_turn_payload → _emit("message.complete") → _goal_followup_after_turn → _after_complete_turn
- Line 1115: publishes session control snapshot after message.complete so Desktop card doesn't paint pre-judge turn count
- except block calls _recover_turn_exception; finally block calls _finish_turn, resets runtime session record, resets transport, clears interim callback, sets session["running"]=False under history_lock, and releases hosted room turn slot
- Logging bookend "tui prompt accepted" appears exactly once per accepted prompt, with agent.session_id re-read to detect rotation traces
- Secret value on line 1086 was redacted in output as [REDACTED_SECRET]

## Concepts
- ContextVar rebinding
- turn execution lifecycle
- tui prompt accepted
- transport binding
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
