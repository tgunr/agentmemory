---
type: FileRead
title: Read optimize.py apply and interactive choice functions
description: Lines 208-237 of /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_mtln0tdn_18f2b60ae3f2
tags: ["MCP toggle", "model routing", "subprocess apply workflow", "fileread"]
timestamp: 2026-09-03T14:45:56.792674+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The observed section defines how optimization suggestions are applied: it toggles MCP servers through APPLY_SCRIPT, then conditionally emits a model-switch command based on route data and whether the model change is actionable. It also begins an interactive prompt for user confirmation.

## Facts
- apply() accepts servers, route, mcp_override, and model_actionable.
- enable_set is mcp_override when provided, otherwise servers.
- It runs APPLY_SCRIPT with --enable and all enable_set values plus --apply, with a 60-second timeout.
- It prints subprocess stdout and returns nonzero exit codes.
- It emits a /model provider/model command only when model_actionable is true and both provider and model exist.
- Otherwise it prints a no-model-change message or no-model-suggestion message.
- _interactive_choice() prompts for apply, modify, or reject and returns a, m, or r.

## Concepts
- MCP toggle
- model routing
- subprocess apply workflow

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
