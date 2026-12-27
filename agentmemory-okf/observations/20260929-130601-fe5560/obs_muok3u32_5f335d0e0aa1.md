---
type: CommandRun
title: Hermes agent codebase inspection via execute_code
description: Python subprocess inspection of sanitize, bind_module, message.start, and __init__ files
resource: agentmemory://observation/obs_muok3u32_5f335d0e0aa1
tags: ["input sanitization", "namespace module binding", "message.start emission", "empty package init", "commandrun"]
timestamp: 2026-09-30T20:27:19.686655+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A Python script inspected four areas of the Hermes agent codebase: the sanitize_user_prompt_text function definition, bind_module usage in server.py, message.start emission sites in prompt_turn.py, and the content of tui_gateway/__init__.py. The findings show sanitization delegates to helper functions, bind_module is documented as call-time critical, message.start is emitted at two locations, and the gateway __init__ is empty.

## Facts
- sanitize_user_prompt_text at line 50 of hermes_cli/input_sanitize.py normalizes text via collapse_repeated_input_artifacts(strip_leaked_bracketed_paste_wrappers(text))
- bind_module reference in tui_gateway/server.py line 24 is a comment about namespace method_ctx.bind_module deleting breaks handlers at call time not import time
- message.start emission occurs in tui_gateway/prompt_turn.py at lines 420 and 1140 via _emit("message.start", sid)
- tui_gateway/__init__.py is empty (0 lines)
- Root path used: /Users/davec/.hermes/hermes-agent

## Concepts
- input sanitization
- namespace module binding
- message.start emission
- empty package init

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/input_sanitize.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/__init__.py`

_Importance: 4 · Confidence: 1_
