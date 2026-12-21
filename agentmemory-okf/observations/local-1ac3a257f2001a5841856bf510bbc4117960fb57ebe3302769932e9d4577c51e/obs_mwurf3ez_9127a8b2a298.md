---
type: WebFetch
title: Kilo AI Gateway docs: kilo-auto/efficient routing and model IDs
description: Web search for Kilo AI API gateway endpoint and kilo-auto/efficient model documentation
resource: agentmemory://observation/obs_mwurf3ez_9127a8b2a298
tags: ["API gateway", "model routing", "kilo-auto/efficient", "model ID format provider/model-name", "API endpoint documentation", "web search", "webfetch"]
timestamp: 2026-11-24T13:58:04.043854+00:00
source: agentmemory
session_id: local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e
importance: 4
confidence: 1
---
# Summary

Used a web search to find documentation for the Kilo AI API gateway and the `kilo-auto/efficient` model. Confirmed the unified `provider/model-name` addressing scheme, the unauthenticated models listing endpoint, and the tiered routing behavior of kilo-auto/efficient including its per-API-interface baseline fallback models.

## Facts
- Kilo AI Gateway exposes hundreds of models via one unified API; models are identified as `provider/model-name` passed as the `model` parameter, so switching models needs no code changes
- Models list endpoint: `GET https://api.kilo.ai/api/gateway/models` — returns pricing, context window, and supported features; no authentication required
- `kilo-auto/efficient` does session-aware routing: classifies each request by difficulty and routes to the cheapest model proven accurate enough; falls back to a baseline model when routing is not confident
- Fallback baseline resolved per API interface for `kilo-auto/efficient`: Completions (default) -> `qwen/qwen3.6-plus` (reasoning enabled); Responses API -> `openai/gpt-5.5` (low reasoning); Messages API -> `anthropic/claude-sonnet-4.6` (low reasoning)
- Other auto virtual models: Frontier uses the `x-kilocode-mode` request header; Free uses deterministic affinity across candidates; Small uses account balance
- Popular model IDs listed include `anthropic/claude-opus-4.7`, `anthropic/claude-sonnet-4.6`, `anthropic/claude-haiku-4.5`, `openai/gpt-5.4`, `openai/gpt-5.4-mini`, `google/gemini-3.1-pro-preview`, `google/gemini-2.5-flash`, `x-ai/grok-4`, `x-ai/grok-code-fast-1`, `deepseek/deepseek-v3.2`, `moonshotai/kimi-k2.5`, `minimax/minimax-m2.7`
- From the models API JSON: `kilo-auto/efficient` ("Auto Efficient") supports text and image inputs, text output, context_length 1000000, max_completion_tokens 65536, pricing prompt/completion -1 (routed/variable)
- Search executed via hermes_tools.web_search with limit=5; tool status ok, duration 345ms

## Concepts
- API gateway
- model routing
- kilo-auto/efficient
- model ID format provider/model-name
- API endpoint documentation
- web search

_Importance: 4 · Confidence: 1_
