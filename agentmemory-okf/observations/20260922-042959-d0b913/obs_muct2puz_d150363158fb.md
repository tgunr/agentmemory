---
type: CommandRun
title: Kilo API gateway test: auth OK, free tier rate-limited, balanced works
description: Tested three endpoints against api.kilo.ai gateway
resource: agentmemory://observation/obs_muct2puz_d150363158fb
tags: ["Kilo API gateway", "model routing", "rate limiting", "kilo-auto/balanced", "zai/glm-5.3-flash", "commandrun"]
timestamp: 2026-09-22T15:05:09.993923+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Tested the Kilo gateway with three calls. Authentication works. The kilo-auto/free model is currently rate-limited upstream by Poolside, returning 429. The kilo-auto/balanced model succeeds and routes to zai/glm-5.3-flash via friendli with multiple fallback providers available. Response includes reasoning content and detailed provider routing metadata.

## Facts
- GET /models returned HTTP 200; auth via Bearer key from /tmp/kilo.key succeeds
- POST chat/completions model=kilo-auto/free returned HTTP 429; rate-limited upstream by Poolside provider (poolside/laguna-s-2.1:free temporarily rate-limited)
- POST chat/completions model=kilo-auto/balanced returned HTTP 200; routed to zai/glm-5.3-flash via friendli provider
- balanced response includes reasoning field and provider_metadata with routing/fallback info
- free tier remedy hint suggests removing own key to use OpenRouter capacity

## Concepts
- Kilo API gateway
- model routing
- rate limiting
- kilo-auto/balanced
- zai/glm-5.3-flash

## Files
- `/tmp/kilo.key`
- `/tmp/kilo.models.json`
- `/tmp/kilo.free.json`
- `/tmp/kilo.bal.json`

_Importance: 5 · Confidence: 1_
