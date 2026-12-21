---
type: Search
title: Search for degraded_reference_policy across Python agent files
description: Searched *.py under /Users/davec/.hermes/hermes-agent/agent for pattern "degraded_reference_policy"
resource: agentmemory://observation/obs_muo1ujbc_eebbb0bb8a3d
tags: ["degraded reference policy", "Mixture of Agents (MoA) reference failure handling", "search"]
timestamp: 2026-09-30T11:56:12.722409+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

A code search for "degraded_reference_policy" returned 61 matches across Python files in the Hermes agent package, truncated after showing moa_loop.py and turn_request_assembly.py. The parameter controls behavior when reference models fail during MoA aggregation, defaulting to "loud", and is wired from preset/config through both the fan-out context assembly and guidance building paths.

## Facts
- Search pattern: degraded_reference_policy; path: /Users/davec/.hermes/hermes-agent/agent; glob: *.py
- Total match count: 61; output truncated
- Matches in moa_loop.py: aggregate_moa_context() parameter degraded_reference_policy defaults to "loud"; _build_guidance() accepts it; preset config reads it via str(preset.get("degraded_reference_policy") or "loud")
- Matches in turn_request_assembly.py: reads moa_config.get("degraded_reference_policy") or "loud" and passes it to aggregate_moa_context
- The policy governs how reference model failures are handled in Mixture of Agents (MoA) synthesis, with "loud" as the default

## Concepts
- degraded reference policy
- Mixture of Agents (MoA) reference failure handling

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_request_assembly.py`

_Importance: 4 · Confidence: 1_
