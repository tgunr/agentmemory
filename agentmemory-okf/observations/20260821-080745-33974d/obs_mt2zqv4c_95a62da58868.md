---
type: Search
title: Viewed model-selection-routing skill documentation
description: skill_view for prompt-time model routing across Kilo, Nous, and Ollama
resource: agentmemory://observation/obs_mt2zqv4c_95a62da58868
tags: ["model routing", "LLM provider selection", "cost optimization", "Kilo gateway", "Ollama API", "search"]
timestamp: 2026-08-21T13:34:30.151963+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

Viewed the model-selection-routing skill content, which documents a prompt-time model router for Hermes that selects cheaper or more appropriate models across Kilo, Nous, and Ollama. The router uses an externalized YAML registry, live Ollama availability checks, priority lists per provider/task, and recent-model stickiness. It is explicitly distinct from config-level failover mechanisms.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author: Hermes Agent, license: MIT
- Purpose: prompt-time model routing to choose cheapest viable provider/model per request instead of manual overrides
- Models referenced across Kilo, Nous, and Ollama providers
- Design modeled on Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel
- Key patterns: externalized registry (models.yaml), live availability via Ollama /api/tags, live metadata overlay, per-task priority list, recent-model memory (state/recent.json), local-first bias at low tier, graceful fallback with --no-api
- Router classifies prompt into (task_type, target_tier) where task_type ∈ {code, research, cheap, general}, then picks first available live model per provider priority list
- Distinct from built-in failover: model.provider/model.default, fallback_providers, cron overrides, provider fallback in session creation

## Concepts
- model routing
- LLM provider selection
- cost optimization
- Kilo gateway
- Ollama API

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `models.yaml`
- `state/recent.json`

_Importance: 4 · Confidence: 1_
