---
type: discovery
title: Discovery of model-selection-routing skill
description: Reviewing the model routing logic and implementation details
resource: agentmemory://observation/obs_mx842d4r_de3f184c427c
tags: ["prompt-time model routing", "dynamic model selection", "Ollama API integration", "model tiering", "externalized registry", "discovery"]
timestamp: 2026-12-03T22:13:05.403616+00:00
source: agentmemory
session_id: local-227287bb3c31dc937d851072a3c5aa92fb5ee9a921f912e5e8e136e39d98c070
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation and design specifications for the model-selection-routing skill. This skill allows for dynamic, per-prompt model selection based on cost and availability, distinct from static configuration-level failover.

## Facts
- The skill 'model-selection-routing' provides prompt-time routing for Kilo, Nous, and Ollama to optimize cost and capability.
- Routing is based on an externalized registry in 'models.yaml' and live availability checks via Ollama '/api/tags'.
- Routing decisions use a priority list per (provider, task_type) and include a 'recent-model memory' via 'state/recent.json'.
- Implementation patterns are modeled after Kilo's 'getSmallModel' logic found in 'packages/kilo-gateway/src/api/models.ts'.
- The router overlays live metadata (parameter_size, context_length) onto registry hints.

## Concepts
- prompt-time model routing
- dynamic model selection
- Ollama API integration
- model tiering
- externalized registry

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `models.yaml`
- `state/recent.json`

_Importance: 5 · Confidence: 1_
