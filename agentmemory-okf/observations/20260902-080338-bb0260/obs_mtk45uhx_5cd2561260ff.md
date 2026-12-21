---
type: discovery
title: Model Selection Routing skill viewed
description: skill_view for model-selection-routing v1.3.0
resource: agentmemory://observation/obs_mtk45uhx_5cd2561260ff
tags: ["model routing", "LLM provider selection", "Ollama API", "models.yaml", "prompt-time routing", "discovery"]
timestamp: 2026-09-02T13:10:12.635130+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

The agent viewed the model-selection-routing skill (v1.3.0 by Hermes Agent), which implements prompt-time model routing to choose the cheapest viable provider/model per request across Kilo, Nous, and Ollama. It uses an externalized models.yaml registry, live Ollama availability via /api/tags, per-task priority lists, and recent-model memory, without replacing built-in config-level failover mechanisms.

## Facts
- Skill name: model-selection-routing
- Version: 1.3.0, author: Hermes Agent, license: MIT
- Purpose: Prompt-time model routing for Kilo, Nous, and Ollama providers
- Registry: externalized models.yaml; no script edits needed to change routing
- Live check: fetches installed models from Ollama /api/tags endpoint
- Task types: code, research, cheap, general; difficulty 0-3; target tier default for cheap/trivial is tier 1
- State: state/recent.json records recent picks for session stickiness
- Fallback: --no-api flag skips Ollama API and marks all Ollama models as not-live
- References Kilo auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel

## Concepts
- model routing
- LLM provider selection
- Ollama API
- models.yaml
- prompt-time routing

## Files
- `models.yaml`
- `state/recent.json`
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`

_Importance: 5 · Confidence: 1_
