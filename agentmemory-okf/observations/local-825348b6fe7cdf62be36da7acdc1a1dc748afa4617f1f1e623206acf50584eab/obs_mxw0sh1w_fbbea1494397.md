---
type: FileRead
title: Read Kilo Code provider profile plugin
description: Read /Users/davec/.hermes/hermes-agent/plugins/model-providers/kilocode/__init__.py (11 lines, 371 bytes)
resource: agentmemory://observation/obs_mxw0sh1w_fbbea1494397
tags: ["Kilo Code provider", "ProviderProfile registration", "plugin model-provider", "API gateway base URL", "fileread"]
timestamp: 2026-12-20T15:47:53.300100+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The agent read the Kilo Code provider plugin to inspect its configuration. The file registers a provider profile that maps the Kilo Code gateway to an API key environment variable and a default auxiliary model, which matters for provider setup and model routing.

## Facts
- File defines a Kilo Code provider profile using ProviderProfile from providers.base, registered via register_provider from providers.
- Provider name is "kilocode" with aliases ("kilo-code", "kilo", "kilo-gateway").
- Required env var is KILOCODE_API_KEY.
- Base URL is https://api.kilo.ai/api/gateway and default auxiliary model is google/gemini-3.6-flash.
- File content is 11 lines, 371 bytes, not truncated, not binary.

## Concepts
- Kilo Code provider
- ProviderProfile registration
- plugin model-provider
- API gateway base URL

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/model-providers/kilocode/__init__.py`

_Importance: 2 · Confidence: 1_
