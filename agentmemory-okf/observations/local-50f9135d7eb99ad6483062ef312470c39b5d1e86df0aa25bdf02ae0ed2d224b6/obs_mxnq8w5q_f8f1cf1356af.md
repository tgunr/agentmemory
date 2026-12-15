---
type: discovery
title: Skill Discovery: model-selection-routing
description: Details on prompt-time model routing logic
resource: agentmemory://observation/obs_mxnq8w5q_f8f1cf1356af
tags: ["prompt-time model routing", "auto-tier routing", "live availability check", "session stickiness", "externalized registry", "discovery"]
timestamp: 2026-12-14T20:30:34.190699+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

The agent discovered the 'model-selection-routing' skill, which provides logic for dynamic, cost-effective model selection at prompt-time. This distinguishes per-prompt routing from configuration-level failover or auxiliary task model setting.

## Facts
- The skill enables prompt-time routing for Kilo, Nous, and Ollama to select the cheapest viable provider/model.
- Routing is distinct from config-level mechanisms like fallback_providers or provider defaults.
- The system uses an externalized registry in models.yaml, similar to Kilo's constants.ts.
- Routing includes a live availability check via Ollama's /api/tags endpoint.
- The router overlays live metadata (parameter_size, context_length) onto the registry hints.
- A "recent-model memory" in state/recent.json provides a score bonus for session stickiness.
- The design is modeled after Kilo's auto-tier routing in packages/kilo-gateway/src/api/models.ts.

## Concepts
- prompt-time model routing
- auto-tier routing
- live availability check
- session stickiness
- externalized registry

## Files
- `packages/kilo-gateway/src/api/models.ts`
- `packages/opencode/src/provider/provider.ts`
- `models.yaml`
- `state/recent.json`

_Importance: 6 · Confidence: 1_
