---
type: CommandRun
title: Prompt turn admissions gate in tui_gateway/prompt_turn.py
description: Ran sed on prompt_turn.py lines 116-260 and grep on use-composer-queue.ts
resource: agentmemory://observation/obs_mufmru6r_4f63bb34efa7
tags: ["session ownership gate", "liveness check", "inflight turn replacement", "crash marker durability", "agent_init_failed retryable error", "commandrun"]
timestamp: 2026-09-24T14:32:03.214316+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the prompt turn admission logic in tui_gateway/prompt_turn.py and attempted to grep the desktop composer queue hook. The output reveals _admit_prompt_turn as the central ownership+liveness gate that validates session slots, closing state, generation staleness, inflight turn replacement, and agent attachment before a turn runs, plus _record_turn_marker for crash durability. This matters because it prevents duplicate turns, stuck sessions, and lost prompts.

## Facts
- _admit_prompt_turn is the ownership + liveness gate every turn source must cross; returns (images, agent) or None
- Session ownership is checked via _ensure_active_session_slot(sid, session); refusal sets running=False, pops _submit_user_row, emits error
- Turns are refused if session is closing or queued_prompt_generation mismatches the session's generation
- Inflight turns with status "error" are replaced via _start_inflight_turn, never appended onto
- Missing agent results in a retryable terminal turn error (layer runtime, code agent_init_failed) to avoid leaving session busy (#111531)
- _record_turn_marker writes a durable crash marker under session home keyed by session_key to detect process death mid-turn
- Command also targeted apps/desktop/src/app/chat/composer/hooks/use-composer-queue.ts for prompt.submit/requestGateway/submit references, but output was truncated
- Related issue references: #94778 (session slot lease), #111531 (agent missing turn thread kill)

## Concepts
- session ownership gate
- liveness check
- inflight turn replacement
- crash marker durability
- agent_init_failed retryable error

## Files
- `tui_gateway/prompt_turn.py`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-queue.ts`

_Importance: 5 · Confidence: 1_
