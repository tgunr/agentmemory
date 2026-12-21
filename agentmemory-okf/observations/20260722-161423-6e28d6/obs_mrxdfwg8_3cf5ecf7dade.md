---
type: CommandRun
title: Model router selected ollama-launch provider with ornith:9b
description: router.py evaluated a general query against tier 1 constraints
resource: agentmemory://observation/obs_mrxdfwg8_3cf5ecf7dade
tags: ["model selection routing", "LLM provider routing", "ollama-launch", "commandrun"]
timestamp: 2026-07-23T10:31:33.893822+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 5
confidence: 1
---
# Summary

A terminal command executed the model selection router script with a natural language query. The router analyzed task type, target tier, and VRAM constraints to select the ollama-launch provider with the ornith:9b model at zero cost, reporting the decision via structured output for the AI agent to consume.

## Facts
- Script: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- Input query: "did the changes for routing get propagated to all profiles?"
- TASK_TYPE: general, TARGET_TIER: 1
- Selected provider: ollama-launch, model: ornith:9b
- VRAM required: 5.6GB, COST_SIGNAL: free, OLLAMA_AVAILABLE: 80
- Reason: Picked by score (lower=better): tier=1, vram=5.6GB, task=general, target_tier=1
- Exit code: 0, no error

## Concepts
- model selection routing
- LLM provider routing
- ollama-launch

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
