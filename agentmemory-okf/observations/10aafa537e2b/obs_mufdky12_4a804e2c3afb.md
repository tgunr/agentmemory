---
type: Search
title: event.text usage in gateway/run_inbound.py
description: grep of inbound gateway event handling shows event.text is read, rewritten, and mutated across the pipeline
resource: agentmemory://observation/obs_mufdky12_4a804e2c3afb
tags: ["event.text", "gateway inbound pipeline", "command rewriting", "event mutation", "Hermes agent", "search"]
timestamp: 2026-09-24T10:14:45.056082+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A grep over the Hermes agent gateway inbound handler revealed how central event.text is to command detection, rewriting, steering, and prompt assembly. This clarifies the event mutation contract used throughout run_inbound.py and is useful when tracing how inbound messages are transformed before agent execution.

## Facts
- Line 71 documents that a rewrite action with {"action": "rewrite", "text"} replaces event.text.
- Line 339 computes response_text as "" when _recognized_cmd else (event.text or "").strip().
- Line 469 normalizes replies with (event.text or "").strip().lstrip("!/").lower().
- Line 637 uses steer_text = (event.text or "").strip(); lines 659 and 663 pass event.text into _redirect_active_turn and assign _interrupt_text.
- Line 666 passes event.text or "" to the delivery adapter via self._delivery_adapter_for(source).
- Lines 737-742 rewrite event.text to an alias quick command target: event.text = f"{target} {event.get_command_args().strip()}".strip().
- Line 789 rewrites event.text using hook_result raw_args; lines 867, 901, 915, 949, and 968 assign event.text from build(), _init_prompt, _blueprint_seed, payload, and moa_payload respectively.
- Line 992 documents mutating event.text and returning (False, None) to fall through to the agent.
- Lines 1107, 1144, 1199, and 1203 handle bundle/skill resolution, rewriting /<bundle> and /<skill> invocations into skill prompts on event.text, and assigning event.text = msg for stacked results.

## Concepts
- event.text
- gateway inbound pipeline
- command rewriting
- event mutation
- Hermes agent

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 4 · Confidence: 1_
