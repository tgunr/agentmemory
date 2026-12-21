---
type: CommandRun
title: Traced prompt.submit text flow and CLI bang handling in hermes-agent
description: Searched tui_gateway/prompt_turn.py and hermes_cli for turn input and ! command routing
resource: agentmemory://observation/obs_mufmrz25_c3b98a5c3d33
tags: ["prompt submit flow", "turn input preparation", "bang shell commands", "tui_gateway prompt_turn", "commandrun"]
timestamp: 2026-09-24T14:32:09.531251+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Investigated how prompt.submit text reaches the agent in hermes-agent, finding that _prepare_turn_input in tui_gateway/prompt_turn.py (line 545) is the key entry point where raw text becomes the turn prompt. Also confirmed hermes_cli/bang_shell.py implements bang (!) shell command handling that does not enter message history. This maps the input path from CLI/TUI submission through turn preparation to agent invocation.

## Facts
- tui_gateway/prompt_turn.py line 545 defines _prepare_turn_input(sid, session, st, text, images), where prompt = text at line 589
- _record_turn_marker at line 171 handles auto_continue marker text vs session text
- _bot_mode_delivery_text at line 19 returns text Bot Mode may render or relay after a completed turn
- hermes_cli/bang_shell.py contains bang shell command handling, noted as never invoked for user/assistant/tool message history
- hermes_cli module list includes __init__.py, _parser.py, active_sessions.py, agent_import.py, approval_mode.py, and 20+ other files

## Concepts
- prompt submit flow
- turn input preparation
- bang shell commands
- tui_gateway prompt_turn

## Files
- `tui_gateway/prompt_turn.py`
- `hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
