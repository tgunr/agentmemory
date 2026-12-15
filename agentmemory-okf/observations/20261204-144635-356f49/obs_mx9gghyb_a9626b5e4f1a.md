---
type: discovery
title: Discovery of model-selection-routing skill
description: Details on prompt-time model routing logic and implementation
resource: agentmemory://observation/obs_mx9gghyb_a9626b5e4f1a
tags: ["prompt-time model routing", "model provider selection", "Ollama API integration", "auto-tier routing", "session stickiness", "discovery"]
timestamp: 2026-12-04T20:47:46.403155+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation for the 'model-selection-routing' skill. This skill allows for dynamic, per-prompt model selection based on cost and availability, rather than relying on static configuration defaults.

## Facts
- The skill provides prompt-time routing for Kilo, Nous, and Ollama to select the cheapest viable provider.
- It is distinct from configuration-level failover (model.provider, fallback_providers).
- Implementation uses an externalized registry (models.yaml) and performs live availability checks via Ollama /api/tags.
- Routing logic includes a live metadata overlay (parameter_size, context_length) and session stickiness via state/recent.json.
- Logic is modeled after Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts.

## Concepts
- prompt-time model routing
- model provider selection
- Ollama API integration
- auto-tier routing
- session stickiness

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`

_Importance: 5 · Confidence: 1_
