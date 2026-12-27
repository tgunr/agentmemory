---
type: Search
title: Search for gateway restart RPC methods in tui_gateway
description: Explored hermes-agent tui_gateway for restart-related method definitions
resource: agentmemory://observation/obs_mxyfardb_eff19d6feedb
tags: ["RPC method registration", "gateway restart", "tui_gateway", "search"]
timestamp: 2026-12-22T08:09:33.455309+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

Searched the hermes-agent tui_gateway package for gateway restart RPC methods and registration patterns. Found restart-related logic distributed across multiple modules rather than a single method, with forward.py handling readiness waits, tools.py handling reload results, and config.py defining registered methods.

## Facts
- methods_groups_forward.py contains READY_WAIT_S constant and logic waiting for starting/restarting gateways
- methods_prompt.py references a hidden restart agent's task shared by transport and gateway
- methods_tools.py returns result keys: sha, gateway_reloaded, platforms_restarted, activation, restart_required
- methods_config.py registers @method decorators: config.get, setup.status, setup.runtime_check, diagnostics.share_nous
- No direct "gateway.restart" RPC method found in initial grep; restart logic spread across forward, prompt, tools, and config modules

## Concepts
- RPC method registration
- gateway restart
- tui_gateway

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_groups_forward.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_config.py`

_Importance: 4 · Confidence: 1_
