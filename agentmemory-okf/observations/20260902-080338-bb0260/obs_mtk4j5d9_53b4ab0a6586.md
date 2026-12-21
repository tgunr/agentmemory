---
type: discovery
title: Viewed model-selection-routing skill (v1.3.0)
description: skill_view returned full skill content for prompt-time model routing across Kilo, Nous, and Ollama
resource: agentmemory://observation/obs_mtk4j5d9_53b4ab0a6586
tags: ["prompt-time model routing", "model provider failover", "models.yaml registry", "Kilo auto-tier routing", "Ollama /api_tags live availability", "配置级路由与提示词级路由区别", "discovery"]
timestamp: 2026-09-02T13:20:33.258722+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

Retrieved the full definition of the model-selection-routing skill, which implements prompt-time model/provider routing across Kilo, Nous, and Ollama. It classifies each request by task type and difficulty, checks live Ollama availability, applies per-provider priority lists and scoring with session stickiness, and falls back gracefully when the Ollama API is unreachable. This matters because it reveals the project's cost-optimization routing architecture and where to edit models.yaml to change behavior.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author: Hermes Agent, license: MIT
- Routes prompts to cheapest viable provider/model among Kilo, Nous, and Ollama at prompt time
- Classifies prompts into task_type {code, research, cheap, general} and difficulty {0..3}, mapping to target_tier
- Uses externalized models.yaml registry; no script edits needed to change routing
- Performs live availability check via Ollama /api/tags; uninstalled models marked live: false and skipped
- Overlays live Ollama metadata (parameter_size, context_length, capabilities) on registry hints; registry tier/good_for/quality_bonus remains source of truth
- Maintains per-task (provider, task_type) priority lists; first available live model is default pick, with scorer override if margin exceeded
- state/recent.json records last few picks for session stickiness score bonus
- Local-first bias at target_tier ≤ 2: local ollama models get strong negative score; hosted models get positive score at tier 1
- Graceful fallback: if Ollama API unreachable, skips live overlay and marks ollama models not-live; --no-api forces this
- Modeled on Kilo auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel

## Concepts
- prompt-time model routing
- model provider failover
- models.yaml registry
- Kilo auto-tier routing
- Ollama /api_tags live availability
- 配置级路由与提示词级路由区别

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `models.yaml`
- `state/recent.json`

_Importance: 5 · Confidence: 1_
