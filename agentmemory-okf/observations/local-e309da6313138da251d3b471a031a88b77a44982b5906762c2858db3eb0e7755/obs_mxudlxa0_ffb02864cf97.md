---
type: CommandRun
title: Searched for _fallback_chain references in agent_init.py
description: grep on ~/.hermes/hermes-agent/agent/agent_init.py to locate fallback chain definitions and call sites
resource: agentmemory://observation/obs_mxudlxa0_ffb02864cf97
tags: ["agent initialization fallback chain", "provider fallback resolution", "walk_init_fallback_chain", "_init_fallback_chain", "commandrun"]
timestamp: 2026-12-19T12:11:10.392974+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep was run to locate all references to _fallback_chain in agent/agent_init.py, revealing the imported fallback chain functions and four call sites across lines 753-2109. This maps out how the agent initializes its provider fallback chain during startup.

## Facts
- Command searched ~/.hermes/hermes-agent/agent/agent_init.py for "_fallback_chain" patterns
- Line 27-28: imports bind_init_fallback_runtime, _fallback_entries, _init_fallback_chain, raise_init_provider_unresolved, walk_init_fallback_chain
- Line 753: docstring reference to walk_init_fallback_chain rung
- Line 788: _pick = walk_init_fallback_chain(agent, fallback_model)
- Line 850: pick = walk_init_fallback_chain(agent, entries, primary=primary)
- Line 2109: _init_fallback_chain(agent, fallback_model)
- Command exited successfully with exit_code 0, duration 719ms

## Concepts
- agent initialization fallback chain
- provider fallback resolution
- walk_init_fallback_chain
- _init_fallback_chain

## Files
- `agent/agent_init.py`

_Importance: 5 · Confidence: 1_
