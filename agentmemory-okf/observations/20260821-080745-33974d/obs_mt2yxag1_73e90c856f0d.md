---
type: FileRead
title: Model selection routing skill viewed
description: Prompt-time provider/model routing across Kilo, Nous, and Ollama
resource: agentmemory://observation/obs_mt2yxag1_73e90c856f0d
tags: ["model routing", "prompt-time routing", "Ollama /api/tags", "externalized registry", "provider fallback", "fileread"]
timestamp: 2026-08-21T13:11:30.332337+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The model-selection-routing skill provides prompt-time routing across Kilo, Nous, and Ollama by classifying each prompt and scoring available models. It combines an externalized registry, live Ollama availability/metadata checks, per-task priority lists, recent-pick memory, and tier-based local/hosted bias, with graceful fallback when Ollama is unreachable.

## Facts
- Skill name model-selection-routing version 1.3.0 by Hermes Agent (MIT)
- Routes prompts to cheapest viable provider/model instead of manual model popup overrides
- Externalized registry in models.yaml; edits change routing without script edits
- Live availability check queries Ollama /api/tags and marks uninstalled models live: false
- Live metadata overlay uses Ollama parameter_size, context_length, and capabilities
- Per-task priority lists per (provider, task_type) with first available model as default pick
- Recent-model memory in state/recent.json adds score bonus for session stickiness
- Local-first bias at low target tier: local Ollama models favored, hosted models penalized at tier 1
- Graceful fallback skips live overlay and marks all Ollama models not-live if API unreachable or --no-api
- Classification produces (task_type, target_tier); task_type in {code, research, cheap, general}

## Concepts
- model routing
- prompt-time routing
- Ollama /api/tags
- externalized registry
- provider fallback

## Files
- `models.yaml`
- `state/recent.json`

_Importance: 4 · Confidence: 1_
