---
type: Search
title: Search for routing and model selection logic
description: Scanning filesystem for keywords related to routing and cost-based provider selection
resource: agentmemory://observation/obs_mrukemil_f84128ba9020
tags: ["model routing", "cost-based provider selection", "automatic model selection", "ComfyUI nodes", "search"]
timestamp: 2026-07-21T11:23:13.146563+00:00
source: agentmemory
session_id: 20260721_061945_d50974
importance: 3
confidence: 1
---
# Summary

The agent performed a broad search across the user's home directory to identify components responsible for model routing, provider cost management, or automatic model selection. This is likely a precursor to implementing or modifying an intelligent model orchestration layer.

## Facts
- Pattern used: (routing|router|fallback|cheapest|cost.*provider|provider.*cost|model.*selector|auto.*model|model.*auto)
- Found 47 files matching the criteria
- Relevant hits found in ComfyUI custom nodes (gemini, grok, luma, wan) and Python site-packages (starlette, aiohttp)

## Concepts
- model routing
- cost-based provider selection
- automatic model selection
- ComfyUI nodes

## Files
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/comfy_api_nodes/nodes_gemini.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/comfy_api_nodes/nodes_grok.py`
- `/Users/davec/Library/Python/3.9/lib/python/site-packages/starlette/routing.py`

_Importance: 3 · Confidence: 1_
