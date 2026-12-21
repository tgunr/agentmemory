---
type: FileRead
title: Read model-selection-routing skill documentation
description: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
resource: agentmemory://observation/obs_mudy59dn_0fd569612fd5
tags: ["model selection routing", "Ollama /api/tags live availability check", "provider failover", "prompt-time routing", "models.yaml externalized registry", "fileread"]
timestamp: 2026-09-23T10:14:52.856331+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The agent read the SKILL.md for the model-selection-routing skill, which documents an automatic model/provider selection system operating at prompt time across Kilo, Nous, and Ollama. The design uses an externalized YAML registry with live Ollama availability checks via /api/tags, per-task priority lists, recent-model stickiness, and graceful fallback when the Ollama API is unreachable. It explicitly distinguishes itself from Hermes' built-in config-level failover mechanisms.

## Facts
- Skill name: model-selection-routing, version 1.3.0, author Hermes Agent, MIT license
- Purpose: Prompt-time model routing for Kilo, Nous, and Ollama to choose cheapest viable provider/model per request
- Design modeled on Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts and packages/opencode/src/provider/provider.ts::getSmallModel
- Seven key patterns: externalized models.yaml registry, live availability check via Ollama /api/tags, live metadata overlay, per-task priority list, recent-model memory (state/recent.json), local-first bias at low target tier, graceful fallback with --no-api
- Classification: task_type ∈ {code, research, cheap, general}, difficulty ∈ {0..3}, target_tier from (task_type, difficulty) table
- Distinction: This skill is prompt-time routing for current request, not a replacement for config-level failover (model.provider, model.default, fallback_providers, cron overrides)

## Concepts
- model selection routing
- Ollama /api/tags live availability check
- provider failover
- prompt-time routing
- models.yaml externalized registry

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
