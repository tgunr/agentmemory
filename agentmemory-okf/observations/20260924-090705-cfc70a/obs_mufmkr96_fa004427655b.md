---
type: discovery
title: Search for prompt.submit implementation
description: Investigating how prompt submission is handled in tui_gateway
resource: agentmemory://observation/obs_mufmkr96_fa004427655b
tags: ["prompt submission", "session history management", "turn-path execution", "RPC dispatch", "discovery"]
timestamp: 2026-09-24T14:26:32.819468+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

The user searched for all occurrences of "prompt.submit" and "prompt_submit" within the tui_gateway directory to understand the flow of user message submissions. The search revealed that the command is a core part of the turn-based execution path and involves complex session history management.

## Facts
- grep results show references in agent_callbacks.py, compute_host.py, host_supervisor.py, hosted_room_server_rpc.py, methods_bot_relay.py, and methods_prompt.py
- host_supervisor.py maps "prompt.submit" to "turn-path"
- methods_prompt.py contains significant logic related to prompt.submit, including history loading and truncation handling

## Concepts
- prompt submission
- session history management
- turn-path execution
- RPC dispatch

## Files
- `~/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `~/.hermes/hermes-agent/tui_gateway/compute_host.py`
- `~/.hermes/hermes-agent/tui_gateway/host_supervisor.py`
- `~/.hermes/hermes-agent/tui_gateway/hosted_room_server_rpc.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_bot_relay.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
