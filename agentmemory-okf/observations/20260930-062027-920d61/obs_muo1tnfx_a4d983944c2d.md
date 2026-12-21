---
type: FileRead
title: Model Selection Routing skill documentation read
description: Read SKILL.md for prompt-time model routing across Kilo, Nous, and Ollama
resource: agentmemory://observation/obs_muo1tnfx_a4d983944c2d
tags: ["prompt-time model routing", "Ollama /api/tags live availability", "Kilo auto-tier routing", "provider failover", "model registry", "fileread"]
timestamp: 2026-09-30T11:55:31.360800+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

Read the SKILL.md for the model-selection-routing Hermes skill, which implements prompt-time model/provider routing inspired by Kilo's auto-tier routing. The document outlines a seven-pattern design including live Ollama availability checks, metadata overlays, priority lists, recent-model stickiness, and graceful fallback, plus a two-step router that classifies prompts by task type/difficulty then selects from provider-prioritized candidates.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Skill name: model-selection-routing, version 1.3.0, author: Hermes Agent, license: MIT
- Provides prompt-time routing to pick cheapest viable provider/model per request, distinct from built-in config failover (model.provider, fallback_providers, cron overrides)
- Design modeled on Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel
- Key patterns: externalized models.yaml registry, live availability via Ollama /api/tags, live metadata overlay (parameter_size, context_length, capabilities), per-task priority list, recent-model memory in state/recent.json, local-first bias at low tier, graceful fallback with --no-api
- Router classifies prompt into task_type ∈ {code, research, cheap, general} and difficulty ∈ {0..3}, then maps to target_tier; cheap/trivial defaults to tier 1
- For each provider in provider_priority order, builds candidate list from live ollama models + hosted registry entries, picks first available model from priority list unless scorer overrides

## Concepts
- prompt-time model routing
- Ollama /api/tags live availability
- Kilo auto-tier routing
- provider failover
- model registry

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
