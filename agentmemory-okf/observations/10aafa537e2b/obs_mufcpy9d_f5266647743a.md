---
type: Search
title: Grep for message/input processing patterns in gateway
description: Searched gateway/run*.py and gateway/session*.py for user_input, handle.*input, process.*message references
resource: agentmemory://observation/obs_mufcpy9d_f5266647743a
tags: ["message processing pipeline", "input handling", "voice channel input", "gateway run scripts", "search"]
timestamp: 2026-09-24T09:50:39.023367+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A grep search located message and input handling patterns across the Hermes gateway codebase. Matches span run_voice.py (voice channel input handler), run_notifications.py (process final/running message formatters), run_turn_followup_ack.py (follow-up classification tied to _process_message_background), run_busy.py (interrupt message handling), run_turn_runner.py (cross-process write guard), and run.py (api_calls message processing guard). This surfaces where inbound user messages enter and flow through the agent gateway.

## Facts
- Command searched ~/.hermes/hermes-agent gateway Python files for input/message processing patterns
- run_voice.py line 241 defines async def _handle_voice_channel_input
- run_notifications.py lines 1981/1996 define _format_process_final_message and _format_process_running_message
- run_turn_followup_ack.py references _process_message_background and _run_agent_queued_followup
- run.py line 3148 notes api_calls never processed user's message when killed at tool loop top
- run_busy.py line 997 references not re-processing user message after interrupt (issue #2170)

## Concepts
- message processing pipeline
- input handling
- voice channel input
- gateway run scripts

## Files
- `gateway/run_voice.py`
- `gateway/run_notifications.py`
- `gateway/run_turn_followup_ack.py`
- `gateway/run_busy.py`
- `gateway/run_turn_runner.py`
- `gateway/run.py`
- `gateway/run_agent_cache.py`

_Importance: 4 · Confidence: 1_
