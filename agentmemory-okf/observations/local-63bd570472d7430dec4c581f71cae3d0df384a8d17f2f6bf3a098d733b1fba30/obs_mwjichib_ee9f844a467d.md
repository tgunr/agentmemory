---
type: Search
title: Kilo AI Gateway OpenAI-compatible API reference discovered
description: Web search results for Kilo Code API gateway endpoint
resource: agentmemory://observation/obs_mwjichib_ee9f844a467d
tags: ["OpenAI-compatible API", "AI gateway", "Kilo AI Gateway", "api-gateway.kilo.ai", "search"]
timestamp: 2026-11-16T16:58:37.854060+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 5
confidence: 1
---
# Summary

A web search for Kilo Code API gateway endpoints returned documentation confirming the Kilo AI Gateway provides an OpenAI-compatible API at https://ai-gateway.kilo.ai/api/v1. The reference covers chat completions, FIM completions, model listing, and TypeSafe System One routing, with Bearer token authentication via KILO_API_KEY. This information is relevant for integrating LLM providers through a single gateway endpoint.

## Facts
- Kilo AI Gateway base URL: https://ai-gateway.kilo.ai/api/v1
- API is OpenAI-compatible with endpoints POST /chat/completions, GET /models, POST /fim/completions
- Authentication uses Authorization: Bearer $KILO_API_KEY header
- TypeSafe System One uses base URL https://ai-gateway.kilo.ai/api with SDK appending /v1/systemone
- GET /models requires no authentication and returns OpenAI-compatible model list
- Example model: anthropic/claude-sonnet-4.5 with context_length 200000

## Concepts
- OpenAI-compatible API
- AI gateway
- Kilo AI Gateway
- api-gateway.kilo.ai

## Files
- `https://kilo.ai/docs/gateway/api-reference`
- `https://kilo.ai/docs/gateway`

_Importance: 5 · Confidence: 1_
