---
type: Search
title: Kilo Code API credits balance and gateway endpoint lookup
description: Research result on Kilo Gateway endpoints and credit balance behavior
resource: agentmemory://observation/obs_mtlozy4y_4ab77fb1dd3a
tags: ["Kilo Gateway", "OpenAI-compatible API", "credits balance", "HTTP 402", "search"]
timestamp: 2026-09-03T15:41:15.533759+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

A web search found how to check Kilo Code credit balance and the base endpoint for the Kilo AI Gateway. The key operational detail is that an empty balance causes paid model requests to fail with HTTP 402 and a JSON error prompting credit purchase.

## Facts
- Kilo AI Gateway provides a unified OpenAI-compatible API with base URL https://api.kilo.ai/api/gateway and access to 500+ models.
- Usage and billing documentation says to check the balance in the Kilo dashboard; when balance reaches zero, requests to paid models return HTTP 402.
- The HTTP 402 response includes a JSON error with code 402, message "Insufficient balance. Please add credits to continue.", and metadata containing a buyCreditsUrl.
- The Kilo credits page at https://app.kilo.ai/credits supports buying credits, viewing balance, and managing auto top-up.
- Related documentation includes the Kilo Gateway docs at https://kilo.ai/docs/gateway and API reference at https://kilo.ai/docs/gateway/api-reference.

## Concepts
- Kilo Gateway
- OpenAI-compatible API
- credits balance
- HTTP 402

_Importance: 4 · Confidence: 1_
