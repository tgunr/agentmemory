---
type: FileRead
title: Read model-selection-routing skill documentation
description: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
resource: agentmemory://observation/obs_mujszeas_4fa5644db138
tags: ["prompt-time model routing", "Ollama /api/tags", "Kilo auto-tier routing", "model registry", "fileread"]
timestamp: 2026-09-27T12:36:58.272405+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

Read the SKILL.md for the model-selection-routing skill, which defines how Hermes automatically selects a cheaper or more appropriate model/provider at prompt time across Kilo, Nous, and Ollama. The document outlines a Kilo-inspired design with an externalized registry, live availability checks via Ollama /api/tags, per-task priority lists, recent-model stickiness, and graceful fallback. This matters as it captures the architectural intent behind prompt-time model routing distinct from built-in config-level failover.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author: Hermes Agent, license: MIT
- Purpose: prompt-time model routing for Kilo, Nous, and Ollama to choose cheapest viable provider/model per request
- Design modeled on Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel
- Router classifies prompt into task_type ∈ {code, research, cheap, general} and difficulty 0..3, then derives target_tier
- Uses externalized models.yaml registry, live Ollama /api/tags availability check, per-task priority lists, recent-model memory, and local-first bias at target_tier ≤ 2
- Graceful fallback skips live overlay and marks ollama models not-live when Ollama API is unreachable (--no-api flag)

## Concepts
- prompt-time model routing
- Ollama /api/tags
- Kilo auto-tier routing
- model registry

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
