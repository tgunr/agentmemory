---
type: FileRead
title: Read model-selection-routing skill definition
description: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
resource: agentmemory://observation/obs_mt4i65tq_2d6ecd54d309
tags: ["model-selection-routing", "prompt-time model routing", "Kilo auto-tier routing", "Ollama /api_tags live availability", "per-task priority list", "fileread"]
timestamp: 2026-08-22T14:58:03.131024+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read the SKILL.md file defining the model-selection-routing skill for the Hermes AI agent system. The skill enables automatic prompt-time model/provider selection across Kilo, Nous, and Ollama, using an externalized registry, live model availability checks, per-task priority lists, and recent-model memory. It is modeled directly on Kilo's auto-tier routing patterns and is distinct from built-in config-level failover mechanisms.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author Hermes Agent, license MIT
- Provides prompt-time model routing for Kilo, Nous, and Ollama providers to choose cheapest viable model per request
- Uses externalized models.yaml registry, live availability check via Ollama /api/tags, per-task priority lists, recent-model memory in state/recent.json
- Classifies prompts into task_type {code, research, cheap, general} and difficulty {0..3}, then maps to target_tier
- Modeled on Kilo's auto-tier routing patterns from packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel
- Has local-first bias at low target tiers and graceful fallback when Ollama API is unreachable

## Concepts
- model-selection-routing
- prompt-time model routing
- Kilo auto-tier routing
- Ollama /api_tags live availability
- per-task priority list

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
