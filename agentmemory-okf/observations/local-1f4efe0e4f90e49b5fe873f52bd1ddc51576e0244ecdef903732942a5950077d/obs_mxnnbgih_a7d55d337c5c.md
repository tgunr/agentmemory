---
type: discovery
title: Discovery of model-selection-routing skill
description: Exploring Hermes prompt-time model routing capabilities
resource: agentmemory://observation/obs_mxnnbgih_a7d55d337c5c
tags: ["prompt-time model routing", "auto-tier routing", "model provider fallback", "Ollama API integration", "session stickiness", "discovery"]
timestamp: 2026-12-14T19:08:35.033361+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the `model-selection-routing` skill. This skill allows for dynamic, per-prompt model selection based on cost and availability, utilizing live Ollama metadata and a registry-based priority system.

## Facts
- The skill enables prompt-time routing for Kilo, Nous, and Ollama to select the cheapest viable provider.
- It is distinct from configuration-level failover mechanisms like `fallback_providers`.
- Routing logic is modeled after Kilo's auto-tier routing in `packages/kilo-gateway/src/api/models.ts` and `packages/opencode/src/provider/provider.ts`.
- The system uses an externalized registry (`models.yaml`) and performs live availability checks via Ollama's `/api/tags` endpoint.
- Routing decisions use a combination of per-task priority lists, live metadata (context length, parameter size), and session stickiness via `state/recent.json`.

## Concepts
- prompt-time model routing
- auto-tier routing
- model provider fallback
- Ollama API integration
- session stickiness

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `models.yaml`
- `state/recent.json`

_Importance: 5 · Confidence: 1_
