---
type: Search
title: Fallback model chain logic located in agent_init.py
description: Searched Hermes agent codebase for fallback references
resource: agentmemory://observation/obs_mxudsh12_75e54bbbda92
tags: ["fallback model chain", "client initialization fallback", "hermes agent", "search"]
timestamp: 2026-12-19T12:16:15.926997+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent codebase for fallback-related code. Results show fallback model chain logic is concentrated in agent/agent_init.py, with functions for routing client kwargs, walking the fallback chain, initializing OpenAI clients, and building fallback clients on initialization failure. No fallback references were found in managed_worker.py.

## Facts
- Command searched agent/managed_worker.py for "fallback" and agent/agent_init.py + hermes_cli/kanban_worker_client.py for "fallback_model"
- No matches in managed_worker.py; multiple matches in agent/agent_init.py including _routed_client_kwargs, walk_init_fallback_chain, _init_openai_client, _build_on_init_fallback, _fallback_entries, _build_client
- fallback_model parameter appears in function signature at agent/agent_init.py:2028
- Fallback logic at line 838 calls _build_on_init_fallback when primary client init fails

## Concepts
- fallback model chain
- client initialization fallback
- hermes agent

## Files
- `agent/agent_init.py`
- `agent/managed_worker.py`
- `hermes_cli/kanban_worker_client.py`

_Importance: 5 · Confidence: 1_
