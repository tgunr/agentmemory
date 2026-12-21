---
type: CommandRun
title: Router.py model selection tested with and without --tier 2
description: Ran the model-selection routing script for task "explain the moa preset config"
resource: agentmemory://observation/obs_muuvwonv_e3455c52581f
tags: ["model selection routing", "tier-based LLM provider selection", "cost signal and Ollama availability", "commandrun"]
timestamp: 2026-10-05T06:44:18.520191+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed router.py twice to observe model routing decisions. Without --tier it selected a kilocode efficient model at tier 1 with low cost and no Ollama available; with --tier 2 it selected qwen3:4B via ollama-launch at tier 2 with free cost and full Ollama availability, demonstrating tier-aware provider and model selection.

## Facts
- Script path: ~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- Without --tier: TARGET_TIER=1, PROVIDER=kilocode, MODEL=kilo-auto/efficient, COST_SIGNAL=low, OLLAMA_AVAILABLE=0, reason="Priority-list pick for general (tier 2); scored 0.0 vs best 8.0."
- With --tier 2: TARGET_TIER=2, PROVIDER=ollama-launch, MODEL=qwen3:4B, COST_SIGNAL=free, OLLAMA_AVAILABLE=100, reason="Picked by score (lower=better): tier=2, vram=2.5GB, task=general, target_tier=2."
- Both runs: TASK_TYPE=general, REPROMPT="explain the moa preset config", exit_code=0, duration=4.5s

## Concepts
- model selection routing
- tier-based LLM provider selection
- cost signal and Ollama availability

## Files
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
