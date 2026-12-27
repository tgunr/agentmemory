---
type: CommandRun
title: Inspected prompt_turn events and input sanitization
description: Grepped event emissions, desktop bang handling, and prompt text normalization
resource: agentmemory://observation/obs_mun1vro1_0254ed5de734
tags: ["prompt_turn events", "message streaming", "input sanitization", "desktop bang command", "commandrun"]
timestamp: 2026-09-29T19:09:24.044501+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The inspection identified the prompt_turn event emission points and confirmed that no desktop leading-bang interception was present in the searched TypeScript files. It also located the prompt sanitization entry point used to normalize user-authored text.

## Facts
- prompt_turn.py emits status.update, message.start, message.delta, message.interim, session.title, message.complete, and error events at lines 132, 347, 368, 388, 420, 653, 701, 708, 733, 961, 1080, and 1109.
- No startsWith('!') matches were found in apps/desktop/src for leading-bang interception.
- sanitize_user_prompt_text is defined at /Users/davec/.hermes/hermes-agent/hermes_cli/input_sanitize.py:50 and applies collapse_repeated_input_artifacts after strip_leaked_bracketed_paste_wrappers.

## Concepts
- prompt_turn events
- message streaming
- input sanitization
- desktop bang command

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/input_sanitize.py`

_Importance: 3 · Confidence: 1_
