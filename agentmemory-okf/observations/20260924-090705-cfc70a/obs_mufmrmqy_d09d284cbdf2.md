---
type: CommandRun
title: Read prompt.submit RPC implementation
description: Examined tui_gateway/methods_prompt.py lines 564-720 and searched desktop chat for prompt.submit usage
resource: agentmemory://observation/obs_mufmrmqy_d09d284cbdf2
tags: ["prompt.submit RPC handler", "session management", "DeliveryAuthor validation", "hosted submit", "turn isolation", "commandrun"]
timestamp: 2026-09-24T14:31:53.571658+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Read the prompt.submit RPC handler implementation to understand how user prompts are processed, including input sanitization, session validation, turn author stamping, hosted submit handling, session slot limits, voice context, and transport rebinding. Also searched the desktop chat frontend for call sites of prompt.submit.

## Facts
- Command ran in ~/.hermes/hermes-agent
- @method("prompt.submit") handler sanitizes text via hermes_cli.input_sanitize.sanitize_user_prompt_text
- display_kind defaults to None unless "hidden" for off-screen/widget intents that must not mint kinds
- title_preview is truncated to 1000 chars and stored in display_metadata
- _turn_author must be a DeliveryAuthor; client-supplied dicts are rejected with error 4124
- Active session slot refusal returns error 4090 before any DB row or agent build
- voice_live_context (max 6000 chars) only persists on voice-live surface
- Hosted room turns with isolated compute workers rejected with error 4121
- grep searched apps/desktop/src/app/chat for prompt.submit requestGateway usages (results truncated)

## Concepts
- prompt.submit RPC handler
- session management
- DeliveryAuthor validation
- hosted submit
- turn isolation

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat`

_Importance: 5 · Confidence: 1_
