---
type: file_write
title: Wrote Kilo provider implementation
description: Added OpenAI-compatible Kilo Code gateway support in src/freefall/providers/kilo.py
resource: agentmemory://observation/obs_mxw0xg16_9cf4e8c955ca
tags: ["Kilo Code gateway", "OpenAI Chat Completions compatible provider", "provider abstraction", "streaming responses", "vision model support", "API key environment variables", "model catalog", "file_write"]
timestamp: 2026-12-20T15:51:45.258090+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The agent wrote a new Kilo Code provider module that adapts the OpenAI-compatible provider to the Kilo gateway. This adds support for model specs, API-key handling, streaming content, and model discovery for Kilo-backed models.

## Facts
- Created /Users/davec/Work/freefall/src/freefall/providers/kilo.py (1510 bytes) with lint ok and verification successful.
- KiloProvider extends OpenAICompatibleProvider and uses vendor "kilo", BASE_URL https://api.kilo.ai/api/gateway, and key envs KILO_API_KEY or KILOCODE_API_KEY.
- Provider raises ProviderError if no key is set and otherwise delegates headers to the parent OpenAICompatibleProvider.
- create() builds a KiloProvider using config.api_key("kilo") and config.base_url("kilo") or the default gateway URL.
- Kilo spec format is kilo:<model>, e.g. kilo:kilo-auto/efficient; Auto Kilo models route per request and efficient is cheapest capable, with 1M context and image support.
- Responses stream image_url parts and delta.content; reasoning chunks in delta.reasoning are dropped, and no reasoning_effort is sent because the gateway does not accept it.
- freefall models --provider kilo --vision --tools lists models via src/freefall/catalog.py, and the gateway also exposes models at /models without a key.

## Concepts
- Kilo Code gateway
- OpenAI Chat Completions compatible provider
- provider abstraction
- streaming responses
- vision model support
- API key environment variables
- model catalog

## Files
- `/Users/davec/Work/freefall/src/freefall/providers/kilo.py`

_Importance: 5 · Confidence: 1_
