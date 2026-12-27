---
type: CommandRun
title: Searched tui_gateway for prompt.submit and _run_prompt_submit references
description: execute_code ran hermes_tools.search_files with regex 'prompt.submit|def .*prompt_submit|prompt_submit' on /Users/davec/.hermes/hermes-agent/tui_gateway, limit=40
resource: agentmemory://observation/obs_mumzqm74_35904cf2402c
tags: ["prompt.submit", "_run_prompt_submit", "tui_gateway turn lifecycle", "hermes-agent", "commandrun"]
timestamp: 2026-09-29T18:09:24.443657+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent searched the tui_gateway directory for all references to prompt.submit and _run_prompt_submit to understand how prompt submission flows through the system. The search returned 40 matches across multiple modules including session_notifications.py, compute_host.py, session_auto_continue.py, and others, confirming _run_prompt_submit in prompt_turn.py is a central function driving the turn lifecycle and called from many places.

## Facts
- Search pattern: 'prompt.submit|def .*prompt_submit|prompt_submit'
- Total matches: 40 across 10+ files in tui_gateway
- _run_prompt_submit is defined at prompt_turn.py line 1039
- session_notifications.py calls _run_prompt_submit at lines 168, 232, 253, 257, 295, 666
- compute_host.py calls server._run_prompt_submit at line 261
- session_auto_continue.py references _run_prompt_submit at lines 12, 61, 118, 129
- Output format is path-grouped with line numbers and content rows

## Concepts
- prompt.submit
- _run_prompt_submit
- tui_gateway turn lifecycle
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_compression.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/compute_host.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_attachments.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/compute_host_bridge.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_auto_continue.py`

_Importance: 5 · Confidence: 1_
