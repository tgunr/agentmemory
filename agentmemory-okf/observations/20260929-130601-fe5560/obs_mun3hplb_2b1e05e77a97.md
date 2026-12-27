---
type: CommandRun
title: Inspect message.start emissions and terminal guard delegation
description: Grepped prompt_turn.py and terminal_tool.py for event emission and guard behavior
resource: agentmemory://observation/obs_mun3hplb_2b1e05e77a97
tags: ["message.start event", "terminal approval callback", "guard delegation", "commandrun"]
timestamp: 2026-09-29T19:54:27.401982+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Explored where message.start is emitted in prompt_turn.py and how terminal guards are invoked. The guard wrapper delegates approval handling to a consolidated implementation rather than implementing blocking logic inline.

## Facts
- prompt_turn.py emits "message.start" at line 420 inside a try block before calling _run_prompt_submit.
- prompt_turn.py also emits "message.start" at line 1080 when not muted.
- terminal_tool._check_all_guards delegates to _check_all_guards_impl with approval_callback=_get_approval_callback() and has_host_access.
- The _check_all_guards wrapper itself does not directly block or prompt.

## Concepts
- message.start event
- terminal approval callback
- guard delegation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 3 · Confidence: 1_
