---
type: CommandRun
title: Fetched Kilo AI Gateway docs; auth page loaded, overview 404
description: curl + strip.py on kilo.ai/docs/gateway/authentication and overview
resource: agentmemory://observation/obs_mtlp2ngd_50dc9de37f0d
tags: ["API authentication", "Bearer token", "JWT", "API gateway", "BYOK (Bring Your Own Key)", "organization tokens", "rate limiting", "commandrun"]
timestamp: 2026-09-03T15:43:21.657662+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to download and strip two Kilo AI Gateway documentation pages. The authentication page loaded and revealed supported auth methods (API key/Bearer JWT, organization tokens, anonymous free-model access, and BYOK with a long provider list). The overview endpoint returned a 404, so that page's content was unavailable. This is external API reconnaissance useful for integrating with the Kilo gateway.

## Facts
- Fetched https://kilo.ai/docs/gateway/authentication to /tmp/auth.html and https://kilo.ai/docs/gateway/overview to /tmp/overview.html
- Authentication page extracted successfully; overview page returned 404 - Page Not Found
- Kilo AI Gateway primary auth: Bearer token in Authorization header; API keys are JWT tokens tied to a Kilo account
- API baseURL: https://api.kilo.ai/api/gateway
- Organization tokens use header X-KiloCode-OrganizationId, have 15-minute expiry, and enforce model allow lists, provider restrictions, and per-user spending limits
- Anonymous access supports free models only (:free tagged), rate-limited at 200 requests/hour per IP
- BYOK (Bring Your Own Key) supported providers include Anthropic, AWS Bedrock, Google AI Studio, OpenAI, MiniMax, Mistral, NVIDIA, Ollama Cloud, OpenCode, Z.AI, and others
- BYOK requests are billed directly by the provider; Kilo adds no markup

## Concepts
- API authentication
- Bearer token
- JWT
- API gateway
- BYOK (Bring Your Own Key)
- organization tokens
- rate limiting

## Files
- `/tmp/auth.html`
- `/tmp/overview.html`
- `/tmp/strip.py`

_Importance: 5 · Confidence: 1_
