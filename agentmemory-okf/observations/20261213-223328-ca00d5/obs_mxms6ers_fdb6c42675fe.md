---
type: discovery
title: Skill view: model-selection-routing v1.3.0
description: Prompt-time model routing for Kilo, Nous, and Ollama
resource: agentmemory://observation/obs_mxms6ers_fdb6c42675fe
tags: ["prompt-time model routing", "Ollama /api/tags live availability check", "model failover and fallback providers", "Kilo auto-tier routing", "cost-optimized model selection", "discovery"]
timestamp: 2026-12-14T04:36:51.400561+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

Viewed the model-selection-routing skill content, which implements prompt-time model routing across Kilo, Nous, and Ollama to auto-select cheaper viable models. It is explicitly distinct from config-level failover and auxiliary side-task model config, and is modeled on Kilo's auto-tier routing patterns including live availability checks and per-task priority lists.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author Hermes Agent, license MIT
- Purpose: choose the cheapest viable provider/model per prompt instead of manual override from the model popup
- Supports providers: Kilo, Nous, and Ollama
- Distinct from built-in failover (model.provider/model.default, fallback_providers, cron overrides) and auxiliary side-task model config
- Design patterns: externalized models.yaml registry, live availability via Ollama /api/tags, live metadata overlay, per-task priority list, recent-model memory in state/recent.json, local-first bias at target_tier <= 2
- Referenced implementations: packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel

## Concepts
- prompt-time model routing
- Ollama /api/tags live availability check
- model failover and fallback providers
- Kilo auto-tier routing
- cost-optimized model selection

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `state/recent.json`

_Importance: 4 · Confidence: 1_
