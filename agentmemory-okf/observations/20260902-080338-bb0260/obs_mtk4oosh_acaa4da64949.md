---
type: FileRead
title: Read models.yaml model routing configuration
description: Inspected /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml via inline Python
resource: agentmemory://observation/obs_mtk4oosh_acaa4da64949
tags: ["model selection routing", "LLM provider fallback", "YAML configuration registry", "model tiering", "fileread"]
timestamp: 2026-09-02T13:24:51.709140+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

An inline Python script read the models.yaml configuration file that drives Hermes model selection routing. The file defines provider connections, per-task model priority lists with fallbacks, provider preference order, cost heuristics, and a structured model registry with tiers and capabilities. This is the central configuration for both /route and /model-switch, making it a key piece of the agent's model routing architecture.

## Facts
- File exists at /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml
- File is single source of truth for /route prompt-time routing and /model-switch actuator; no caching, edits take effect on next call
- Providers configured: ollama-launch (http://localhost:11434/v1), kilocode (https://api.kilo.ai/api/gateway), nous (https://inference-api.nousresearch.com/v1), openrouter (https://openrouter.ai/api/v1)
- Provider priority order: ollama-launch, kilocode, nous, openrouter
- Per-task priority lists exist for cheap, code, research, general tasks per provider with model fallbacks
- Cost signals: ollama-launch free, kilocode low, nous free, openrouter free
- Registry contains tier (1=fastest/cheapest, 2=balanced, 3=capable) and good_for metadata per model; live Ollama data overlays ollama-launch hints
- Model IDs verified live against Nous inference API, Kilo gateway, and OpenRouter on 2026-08-29

## Concepts
- model selection routing
- LLM provider fallback
- YAML configuration registry
- model tiering

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 5 · Confidence: 1_
