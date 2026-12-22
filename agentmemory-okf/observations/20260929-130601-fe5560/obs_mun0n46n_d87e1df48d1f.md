---
type: FileRead
title: Read prompt/voice contract schema
description: First 120 lines of prompt_voice.py loaded
resource: agentmemory://observation/obs_mun0n46n_d87e1df48d1f
tags: ["Pydantic contract models", "WireEnum", "prompt.submit", "voice wake-word", "truncation consent", "client surface", "survivor row rebinding", "fileread"]
timestamp: 2026-09-29T18:34:40.744293+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

The read exposed wire-contract types for prompt.submit and voice/wake-word behavior, including truncation consent and survivor row rebinding. These schemas define how TUI gateway clients submit prompts and how results report queued, steered, redirected, or streaming states; the observation stopped before the full method registration.

## Facts
- The file /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py is a Pydantic contract module covering prompt submission, attachments, side agents, approvals, batch-clarify locks, and voice/wake-word control.
- Its docstring says profile rides on every method and desktop routes session-scoped calls through requestForOwnedSession, requestForBot, and requestGatewayForProfile.
- ClientSurface is a WireEnum with values hud and voice_live; unknown surface values clear the surface.
- PromptSubmitParams extends SessionParams and defines text as JsonValue plus display_kind, interrupted, queued, voice_context, title_preview, truncation fields including confirm_truncate and confirm_empty_truncate, rebind_survivor_row_ids, and excluded in-process fields hosted_task, turn_author, and hosted_terminal_callback with aliases _hosted_task, _turn_author, and _hosted_terminal_callback.
- PromptSubmitStatus has streaming, queued, steered, and redirected values; PromptSubmitResult includes status, voice_stopped, user_row_id, survivor_user_row_ids, survivor_row_id_map, and turn_isolation.
- The read output was truncated at line 76 while registering method("prompt.submit", ...), so later schema or method definitions were not observed.

## Concepts
- Pydantic contract models
- WireEnum
- prompt.submit
- voice wake-word
- truncation consent
- client surface
- survivor row rebinding

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 6 · Confidence: 1_
