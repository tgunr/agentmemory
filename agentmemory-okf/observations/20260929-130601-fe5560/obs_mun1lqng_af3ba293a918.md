---
type: CommandRun
title: Inspected prompt_turn.py follow-up turn and notification logic
description: Ran sed/grep on /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py to view lines 400-470 and locate _emit definition
resource: agentmemory://observation/obs_mun1lqng_af3ba293a918
tags: ["follow-up turn dispatch", "session management", "notification draining", "process_registry", "commandrun"]
timestamp: 2026-09-29T19:01:36.170922+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

An execute_code hook ran sed and grep against prompt_turn.py to extract the follow-up turn dispatch chain and locate the _emit definition. The output reveals the post-turn followup ordering (steer, queued prompt, goal continuation, notification drain) and shows _emit is referenced but its definition was not found in the grepped range, indicating it may be defined elsewhere or outside the inspected lines.

## Facts
- File inspected: /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py
- Lines 400-470 show voice TTS fallback, _dispatch_followup_turn, and _run_post_turn_followups functions
- _dispatch_followup_turn chains a follow-up turn, calls _emit("message.start", sid), _run_prompt_submit, and handles on_done/on_error with running flag release under history_lock
- _run_post_turn_followups orders: pending steer requeue, queued prompt drain, goal continuation via _session_turn_admission, then process_registry.drain_notifications with ownership check _session_owns_notification_event
- grep for "def _emit" returned no visible match in the inspected output

## Concepts
- follow-up turn dispatch
- session management
- notification draining
- process_registry

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
