---
type: FileRead
title: Read Kilo AI Gateway reference doc (api-access skill)
description: references/kilo-gateway.md from api-access skill
resource: agentmemory://observation/obs_mwa4bc2o_558cbc873b50
tags: ["Kilo AI Gateway", "BYOK (Bring Your Own Key)", "billing attribution", "access delegation", "org token", "OpenAI-compatible API", "fileread"]
timestamp: 2026-11-10T03:15:53.947424+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 7
confidence: 1
---
# Summary

The api-access skill's Kilo gateway reference was read, documenting the OpenAI-compatible gateway endpoint, auth, model tiers, four access scopes (anonymous, personal, org token, BYOK), and billing truth. Critically, per-response metering fields are unreliable for cost attribution; the balance endpoint must be diffed using a controlled pair (free route as control, paid route as measurement). Personal keys grant whole-account access with no partial revoke, so they should not be shared with others.

## Facts
- Base URL: https://ai-gateway.kilo.ai/api/v1; probes GET /models and POST /chat/completions; auth via Bearer token (JWT tied to Kilo account)
- Env var in Hermes: KILOCODE_API_KEY in ~/.hermes/.env; CLI config at ~/.config/kilo/kilo.jsonc with provider kilo
- Model router families (kilo-auto/*): efficient, frontier, balanced, small, free; read current list from /models rather than hardcoding
- Anonymous (no key): :free-tagged models only, ~200 req/hour per IP; personal key exposes whole account with no per-person cap or partial revoke
- Organization token: send X-KiloCode-OrganizationId header; short-lived (~15 min), enforces org policy (model allow lists, provider restrictions, per-user spending limits) plus analytics
- BYOK: provider keys registered in app.kilo.ai dashboard, encrypted AES-256; inventory via GET https://api.kilo.ai/api/trpc/byok.list?input=%7B%7D; models with hasUserByokAvailable: true are the only ones a personal key can touch; no request-level opt-out
- Balance endpoint https://api.kilo.ai/api/profile/balance returns {"balance":..., "isDepleted":...} and is the only authoritative billing statement
- Per-response metering fields (is_byok, cost) are unreliable: measured on paid kilo-auto/frontier route with one BYOK provider, responses reported is_byok: true and cost: 0 while balance fell ~$0.0032 per ~300-token call
- Controlled-pair measurement method: read B0, send N to kilo-auto/free (must be unchanged), send N to paid route, diff balance for real unit cost; size daily caps in dollars not requests
- Wrong host or missing /api/v1 returns HTML/marketing 404 that looks like outage; verify path before blaming key

## Concepts
- Kilo AI Gateway
- BYOK (Bring Your Own Key)
- billing attribution
- access delegation
- org token
- OpenAI-compatible API

## Files
- `references/kilo-gateway.md`

_Importance: 7 · Confidence: 1_
