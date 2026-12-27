---
type: FileRead
title: Viewed api-access skill
description: Third-party API endpoints, auth styles, and key testing skill
resource: agentmemory://observation/obs_mwa4b58b_19cbeaa5882f
tags: ["API key testing", "provider auth styles", "credential discovery", "fileread"]
timestamp: 2026-11-10T03:15:45.077269+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

Viewed the api-access skill which documents how to talk to third-party provider APIs from this Mac, including credential discovery, base path confirmation, auth style testing, and verified provider references for Abacus.AI and Kilo AI Gateway.

## Facts
- Skill located at integrations/api-access/SKILL.md in /Users/davec/.hermes/skills
- Provides workflow for testing provider API keys: find credential in Apple Notes or ~/.hermes/.env, confirm base path, try documented auth style then variants, read provider client source for undocumented endpoints
- Credentials stored in Apple Notes (named *_API_KEY) or ~/.hermes/.env; keychain entries are Electron cookie-encryption keys not API keys
- Verified providers: Abacus.AI (base https://api.abacus.ai/api/v1/, apiKey header; 404-HTML = wrong path, 403-JSON = bad key) and Kilo AI Gateway (OpenAI-compatible https://ai-gateway.kilo.ai/api/v1, account-tied JWT; anonymous = :free models only)
- Pitfalls: HTML 404 is path problem not outage; 403 JSON shape may mean wrong header style not invalid key; Notes keys go stale
- Linked reference files: references/abacus-ai.md and references/kilo-gateway.md

## Concepts
- API key testing
- provider auth styles
- credential discovery

## Files
- `integrations/api-access/SKILL.md`

_Importance: 4 · Confidence: 1_
