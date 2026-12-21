---
type: Search
title: Kilo Auto model tiers: frontier, efficient, free, small
description: Web search on Kilo Code auto-model routing and capability/cost differences
resource: agentmemory://observation/obs_mto2nabx_ebc656f267c6
tags: ["Kilo auto model tiers", "model routing", "cost-capability tradeoff", "kilo-auto/frontier", "kilo-auto/efficient", "kilo-auto/free", "OpenRouter free models", "session-aware routing", "search"]
timestamp: 2026-09-05T07:38:51.785054+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 4
confidence: 1
---
# Summary

The search returned Kilo Code documentation describing the kilo-auto/frontier, efficient, free, and small model tiers. It explains that frontier prioritizes maximum capability for demanding and reasoning-heavy work, efficient minimizes cost per task via session-aware difficulty classification, and free routes among currently available OpenRouter free models. The docs also describe tier-specific routing mechanics, server-side model mapping updates, and when users should select an explicit model instead.

## Facts
- Auto Model is a smart routing system that selects an underlying model per request; each tier uses its own routing strategy to balance cost and capability.
- kilo-auto/frontier is paid and targets maximum capability with the best available models; it routes reasoning-heavy tasks (planning, architecture, debugging) to different models than implementation tasks (coding, building, exploring).
- kilo-auto/efficient is paid and targets the lowest cost per task; it is session-aware, classifies request difficulty in real time, routes to the cheapest model proven accurate enough based on Kilo benchmarks, keeps a model across related turns, and falls back to a fixed cost-effective baseline if routing cannot be decided.
- kilo-auto/free is free and routes to the best available free models on OpenRouter, splitting traffic across them; mappings are updated server-side as promotional availability changes, quality is lower than paid tiers, and models may change.
- Recommended as a good default for most developers seeking strong assistance without frontier pricing; choose a specific model instead if cost is irrelevant, unique capabilities such as very long context windows are needed, a specialized provider or local model is used, or full control over model selection is required.
- Provider docs note Auto virtual models use tier-specific routing: Frontier uses the x-kilocode-mode request header; Efficient classifies task difficulty in session context and falls back to the API interface for its baseline model; Free uses deterministic affinity across available candidates; Small uses account balance.
- Underlying models behind each kilo-auto/* tier are updated server-side as better options or provider changes become available.
- Source URLs: https://kilo.ai/docs/code-with-ai/agents/auto-model and https://kilo.ai/docs/gateway/models-and-providers

## Concepts
- Kilo auto model tiers
- model routing
- cost-capability tradeoff
- kilo-auto/frontier
- kilo-auto/efficient
- kilo-auto/free
- OpenRouter free models
- session-aware routing
- benchmark-based model selection

_Importance: 4 · Confidence: 1_
