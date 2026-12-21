---
type: FileRead
title: Read turn submission and agent-ready logic in methods_prompt.py
description: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py, lines 490-554
resource: agentmemory://observation/obs_mufmuhv1_762b082fd411
tags: ["session turn management", "agent initialization wait", "history truncation", "turn cancellation handling", "error emission with retryable surface", "fileread"]
timestamp: 2026-09-24T14:34:07.207695+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Read the turn submission pipeline in methods_prompt.py covering the agent-ready wait thread and the lock-protected submit turn admission. This shows how the system handles deferred agent builds, turn cancellation, history truncation, and error emission before actually submitting a prompt to the agent.

## Facts
- File read: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py, offset 490, limit 80
- _run_after_agent_ready (lines 490-522) waits for a deferred agent build via _wait_agent_for_prompt, emits terminal turn error with error_surface {layer: runtime, code: agent_init_failed, retryable: True} on failure, handles cancel before agent ready, then calls _run_prompt_submit
- _lock_in_submit_turn (lines 529-554) runs under history_lock: refuses watch-child races, validates confirm_truncate requires truncation params, applies history truncation via _truncate_history_for_submit, marks session running and in flight
- Error codes observed: 5035 (backend retiring), 4009 (subagent still running), 4004 (confirm_truncate missing truncation params)
- References issue #63078 regarding slow build not eating accepted in-flight message

## Concepts
- session turn management
- agent initialization wait
- history truncation
- turn cancellation handling
- error emission with retryable surface

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
