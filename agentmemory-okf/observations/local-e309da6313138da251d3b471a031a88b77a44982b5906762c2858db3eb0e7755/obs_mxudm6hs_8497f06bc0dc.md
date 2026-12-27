---
type: Search
title: Init fallback chain functions located in agent_init_fallback.py
description: Searched ~/.hermes/hermes-agent agent package for fallback init functions
resource: agentmemory://observation/obs_mxudm6hs_8497f06bc0dc
tags: ["agent init fallback chain", "model fallback resolution", "Python codebase search", "search"]
timestamp: 2026-12-19T12:11:22.336954+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal command inspected agent/agent_init.py imports and grep'd agent/*.py for init fallback function definitions. The results show the fallback initialization logic is centralized in agent/agent_init_fallback.py, with _fallback_entries, _init_fallback_chain, and walk_init_fallback_chain at lines 13, 24, and 57 respectively. This maps how the agent resolves fallback models during initialization.

## Facts
- agent/agent_init.py imports bind_init_fallback_runtime, _fallback_entries, _init_fallback_chain, raise_init_provider_unresolved, walk_init_fallback_chain from agent.agent_init_fallback
- agent/agent_init_fallback.py:13 defines _fallback_entries(fallback_model) -> list[dict[str, Any]]
- agent/agent_init_fallback.py:24 defines _init_fallback_chain(agent, fallback_model)
- agent/agent_init_fallback.py:57 defines walk_init_fallback_chain(agent, fallback_model, *, primary: Optional[tuple[Any, Any]] = None) -> InitFallbackPick
- Command ran in ~/.hermes/hermes-agent with exit code 0

## Concepts
- agent init fallback chain
- model fallback resolution
- Python codebase search

## Files
- `agent/agent_init.py`
- `agent/agent_init_fallback.py`

_Importance: 5 · Confidence: 1_
