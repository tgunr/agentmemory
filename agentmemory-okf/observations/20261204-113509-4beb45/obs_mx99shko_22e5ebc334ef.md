---
type: Observation
title: Viewed Kilo AI Gateway API access skill
description: skill_view of references/kilo-gateway.md returned gateway documentation
resource: agentmemory://observation/obs_mx99shko_22e5ebc334ef
tags: ["API gateway", "JWT authentication", "OpenAI-compatible API", "model routing tiers", "BYOK (bring your own key)", "organization token", "observation"]
timestamp: 2026-12-04T17:41:08.472324+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the api-access skill from references/kilo-gateway.md, documenting the Kilo AI Gateway's endpoints, authentication, model tiers, and access scopes. The documentation confirms the gateway is OpenAI-compatible, serves only chat-style endpoints, and supports anonymous, personal, organization, and BYOK access models. This information is relevant for integrating Kilo-backed clients and understanding credential sharing limits.

## Facts
- Canonical base URL: https://api.kilo.ai/api/gateway/v1; legacy alias https://ai-gateway.kilo.ai/api/v1
- Auth uses Bearer JWT via env vars KILOCODE_API_KEY and KILO_API_KEY in ~/.hermes/.env
- Gateway serves only /chat/completions, /responses, /messages; no FIM /v1/completions endpoint
- GET /models verified with 200 response listing ~380 models
- Model tiers include efficient, frontier, balanced, small, free under kilo-auto/*
- Access scopes: anonymous free models (~200 req/hr per IP), personal key (full account), organization token via X-KiloCode-OrganizationId, BYOK provider keys
- CLI config at ~/.config/kilo/kilo.jsonc with provider: kilo

## Concepts
- API gateway
- JWT authentication
- OpenAI-compatible API
- model routing tiers
- BYOK (bring your own key)
- organization token

## Files
- `references/kilo-gateway.md`

_Importance: 5 · Confidence: 1_
