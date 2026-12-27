---
type: CommandRun
title: Inspect guard checking and message.start emission in Hermes agent
description: Searched terminal_tool.py and prompt_turn.py in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muokfezi_b50779dc5e2b
tags: ["command guard checking", "message.start emission", "follow-up turn dispatch", "commandrun"]
timestamp: 2026-09-30T20:36:19.991935+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

An agent ran Python code to inspect two areas of the Hermes agent codebase: the dependency-free guard checking mechanism in terminal_tool.py and how the server emits message.start for delta turns in prompt_turn.py. The inspection confirmed _check_all_guards is implemented locally and called at line 1022, and that _dispatch_followup_turn emits message.start via _emit before submitting prompts.

## Facts
- _check_all_guards is defined at line 148 in tools/terminal_tool.py, imported at line 124, and called at line 1022 with docker host access flag
- _dispatch_followup_turn in tui_gateway/prompt_turn.py emits "message.start" via _emit("message.start", sid) before running _run_prompt_submit
- The code execution confirmed both patterns exist and executed successfully with exit code 0

## Concepts
- command guard checking
- message.start emission
- follow-up turn dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
