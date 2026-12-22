---
type: Search
title: Search for MoA provider references in agent package
description: Searched *.py files under /Users/davec/.hermes/hermes-agent/agent for MoA provider patterns
resource: agentmemory://observation/obs_muo1wiqg_78366be0af85
tags: ["MoA provider (Mixture-of-Agents)", "provider detection", "moa runtime binding", "search"]
timestamp: 2026-09-30T11:57:45.281639+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Searched Python files in the agent package for MoA (Mixture-of-Agents) provider references. Results show MoA is handled as a virtual provider facade across surface switching, turn context model sanitization, and agent initialization, with special handling to avoid re-stamping api_content sidecars and to resolve aggregator models for tool-call sanitization.

## Facts
- Total match count: 217 (truncated at 40 results)
- Matches found in surface_switch.py: MoA and codex_app_server turns skip api_content sidecar stamping (lines 113-121)
- Matches found in turn_context.py: MoA mode uses aggregator model for strict-API tool-call sanitization (lines 1175-1183)
- Matches found in agent_init.py: _init_moa_client function and fallback restore binding moa runtime (lines 777-885)
- Search pattern: "moa"|provider.*==.*moa|moa.*provider.*register|active_preset

## Concepts
- MoA provider (Mixture-of-Agents)
- provider detection
- moa runtime binding

## Files
- `/Users/davec/.hermes/hermes-agent/agent/surface_switch.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`

_Importance: 5 · Confidence: 1_
