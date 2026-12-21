---
type: Search
title: Kilo Code free model list and gateway endpoint
description: Web search found Kilo AI Gateway docs for free model IDs and API behavior.
resource: agentmemory://observation/obs_mt4j5xbp_4a807e8f6b86
tags: ["Kilo AI Gateway", "API models endpoint", "free models", "rate limiting", "kilo-auto/free", "model selection", "search"]
timestamp: 2026-08-22T15:25:51.730276+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 2
confidence: 1
---
# Summary

A web search for Kilo Code free models found Kilo AI Gateway documentation and source references. It exposed the models endpoint, free model identifiers, anonymous rate limits, and the dynamic kilo-auto/free model resolution behavior useful for gateway and API configuration.

## Facts
- Kilo AI Gateway provides a unified API and model switching by changing the model ID string without code changes.
- The models endpoint is GET https://api.kilo.ai/api/gateway/models and returns model information including pricing, context window, and supported features; no authentication is required for this endpoint.
- Free model IDs include stepfun/step-3.7-flash:free, poolside/laguna-s-2.1:free, poolside/laguna-xs-2.1:free, nvidia/nemotron-3-ultra-550b-a55b:free, tencent/hy3:free, and openrouter/free for the best available free model.
- A GitHub docs copy lists poolside/laguna-m.1:free instead of some Poolside models and omits tencent/hy3:free, showing free model availability can shift.
- Free models are available to authenticated and anonymous users; anonymous requests are identified by IP and rate-limited to 200 requests per hour per IP address.
- kilo-auto/free is free with limited capability and no credits required; its model is selected dynamically per session from a curated set of free models, with server-side mapping updates.
- Gateway auth requires an Authorization bearer API key unless using a free model, Content-Type application/json, and optionally X-KiloCode-OrganizationId for organization context.

## Concepts
- Kilo AI Gateway
- API models endpoint
- free models
- rate limiting
- kilo-auto/free
- model selection

_Importance: 2 · Confidence: 1_
