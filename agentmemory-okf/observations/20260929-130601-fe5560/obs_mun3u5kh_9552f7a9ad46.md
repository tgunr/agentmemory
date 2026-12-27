---
type: CommandRun
title: Inspected bang shell persistence semantics and turn payload builder
description: Grep of cli_info_mixin.py and prompt_turn.py in Hermes agent
resource: agentmemory://observation/obs_mun3u5kh_9552f7a9ad46
tags: ["bang shell command handling", "conversation persistence semantics", "CLI input routing", "turn payload builder", "commandrun"]
timestamp: 2026-09-29T20:04:07.981572+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a Python script that grepped the Hermes agent source to understand how !shell commands are handled and how assistant turns are persisted. The key finding is that bang shell commands bypass the conversation history entirely—they are dispatched before slash routing, consume zero tokens, and leave role alternation and prompt caching untouched. The second grep located _complete_turn_payload in prompt_turn.py but output was truncated before showing the full persistence payload builder.

## Facts
- handle_bang_shell at cli_info_mixin.py:469 runs BEFORE slash routing and before anything is queued for the agent
- Bang commands never become turns: nothing touches conversation_history, zero tokens, role alternation/prompt caching untouched by construction
- handle_bang_shell returns False when text is not a bang command or bang mode is disabled (gateway/cron/API contexts)
- Bang flow: is_bang_command → bang_shell_enabled → parse_bang_command → check_bang_approval → run_bang_command with session-aware cwd
- _complete_turn_payload defined at prompt_turn.py:857 (output truncated)
- Source root: /Users/davec/.hermes/hermes-agent

## Concepts
- bang shell command handling
- conversation persistence semantics
- CLI input routing
- turn payload builder

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 5 · Confidence: 1_
