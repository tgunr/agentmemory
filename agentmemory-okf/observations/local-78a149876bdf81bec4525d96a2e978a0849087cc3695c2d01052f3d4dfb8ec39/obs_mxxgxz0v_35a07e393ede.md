---
type: FileRead
title: Read Kilo Code provider implementation
description: src/freefall/providers/kilo.py
resource: agentmemory://observation/obs_mxxgxz0v_35a07e393ede
tags: ["Kilo Code gateway provider", "OpenAI-compatible provider", "KILO_API_KEY", "proveedor Kilo Code", "fileread"]
timestamp: 2026-12-21T16:07:49.903612+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Read the Kilo Code gateway provider module, which implements an OpenAI-compatible provider for the Kilo AI API gateway at https://api.kilo.ai/api/gateway. The provider supports Auto Kilo models (kilo-auto/efficient, kilo-auto/free) that route per request and handle reasoning chunks by dropping delta.reasoning and yielding only delta.content. API key is sourced from KILO_API_KEY or KILOCODE_API_KEY environment variables.

## Facts
- File path: /Users/davec/Work/freefall/src/freefall/providers/kilo.py
- Class KiloProvider extends OpenAICompatibleProvider, vendor = "kilo"
- BASE_URL = "https://api.kilo.ai/api/gateway"
- KEY_ENVS = ("KILO_API_KEY", "KILOCODE_API_KEY")
- Headers raise ProviderError if no API key is set
- create() factory function instantiates KiloProvider with config API key and base URL
- File size: 1510 bytes, 38 lines, not truncated

## Concepts
- Kilo Code gateway provider
- OpenAI-compatible provider
- KILO_API_KEY
- proveedor Kilo Code

## Files
- `/Users/davec/Work/freefall/src/freefall/providers/kilo.py`

_Importance: 5 · Confidence: 1_
