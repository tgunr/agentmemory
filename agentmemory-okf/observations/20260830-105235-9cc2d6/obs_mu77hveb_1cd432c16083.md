---
type: Search
title: Search for save/load/apply/store functions in optimize.py
description: Found 3 matching function definitions in classify optimization script
resource: agentmemory://observation/obs_mu77hveb_1cd432c16083
tags: ["function discovery", "persistence layer", "optimization application", "search"]
timestamp: 2026-09-18T17:02:14.576883+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

A grep-style search located three persistence/optimization entry points in optimize.py: _store_path for the storage location, _save for persisting classification results (prompt, label, confidence, servers, route), and apply for applying optimization to servers/route with optional MCP override. These functions define how classification outcomes are stored and applied.

## Facts
- File searched: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Pattern: def (save|load|apply|dump|_store|_save)
- Line 71: def _store_path() -> Path:
- Line 182: def _save(prompt: str, label: str, conf: float, servers: list, route: dict,
- Line 209: def apply(servers: list, route: dict, mcp_override: list | None,
- Total matches: 3

## Concepts
- function discovery
- persistence layer
- optimization application

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 2 · Confidence: 1_
