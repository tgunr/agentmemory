---
type: Search
title: grep for "apply(last" in optimize.py
description: Found two call sites of apply() using last snapshot
resource: agentmemory://observation/obs_mtlowoo5_63b5301f128b
tags: ["grep search", "apply function", "snapshot reuse", "search"]
timestamp: 2026-09-03T15:38:43.297866+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

A grep search located two invocations of apply() in optimize.py, both sourcing servers and route from a "last" snapshot object. This indicates the optimization flow reuses the last recorded state when applying classification results.

## Facts
- File: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Line 332: return apply(last.get("servers", []), last.get("route", {}),
- Line 342: return apply(last.get("servers", []), last.get("route", {}),
- Both call sites pass last.get("servers", []) and last.get("route", {})

## Concepts
- grep search
- apply function
- snapshot reuse

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 2 · Confidence: 1_
