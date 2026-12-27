---
type: file_edit
title: Patched kilo-gateway.md with verified gateway details and no-FIM note
description: Skill "api-access" reference updated after live probing
resource: agentmemory://observation/obs_mwa4c16s_06e1d1bc8b87
tags: ["Kilo gateway", "OpenAI-compatible API", "fill-in-the-middle (FIM)", "JWT authentication", "client wiring", "file_edit"]
timestamp: 2026-11-10T03:16:26.498469+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 6
confidence: 1
---
# Summary

The api-access skill's kilo-gateway reference was patched to reflect verified live-probe findings: the canonical gateway host, both accepted env var names, the restricted set of served paths, and the explicit absence of a FIM/completions endpoint. This clarifies that Kilo can back chat/agent features in OpenAI-compatible clients but never inline completion, which should be pointed at a local FIM model.

## Facts
- Canonical base URL is https://api.kilo.ai/api/gateway/v1; legacy alias https://ai-gateway.kilo.ai/api/v1 also works with the same account JWT
- Gateway serves only /chat/completions, /responses, /messages; no other paths
- Auth uses Authorization: Bearer <key> with a JWT tied to the Kilo account
- Hermes env vars: KILOCODE_API_KEY and KILO_API_KEY (~/.hermes/.env), both the same account JWT and both authenticate
- CLI config: ~/.config/kilo/kilo.jsonc with provider kilo and model kilo/kilo-auto/...
- GET /models verified live: 200 with ~380 models; wrong host or missing /api/v1 returns an HTML/marketing 404
- No FIM endpoint: POST /v1/completions is refused with invalid_path error; Kilo cannot do fill-in-the-middle completion
- GUI client wiring details are in client-key-wiring.md

## Concepts
- Kilo gateway
- OpenAI-compatible API
- fill-in-the-middle (FIM)
- JWT authentication
- client wiring

## Files
- `references/kilo-gateway.md`

_Importance: 6 · Confidence: 1_
