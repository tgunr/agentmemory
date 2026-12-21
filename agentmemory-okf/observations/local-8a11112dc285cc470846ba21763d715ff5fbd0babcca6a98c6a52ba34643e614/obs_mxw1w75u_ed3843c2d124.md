---
type: CommandRun
title: Read Kilo provider source file
description: Terminal printed src/freefall/providers/kilo.py via sed
resource: agentmemory://observation/obs_mxw1w75u_ed3843c2d124
tags: ["OpenAI-compatible provider", "Kilo Code gateway", "API key authentication", "streaming delta.content vs delta.reasoning", "commandrun"]
timestamp: 2026-12-20T16:18:46.722726+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A terminal command displayed the first 80 lines of the Kilo provider source. The file implements KiloProvider, an OpenAI-compatible gateway for Kilo Code that routes to many models through a single API key and yields only delta.content while dropping delta.reasoning chunks.

## Facts
- Command: cd /Users/davec/Work/freefall; sed -n 1,80p src/freefall/providers/kilo.py
- File defines KiloProvider extending OpenAICompatibleProvider with vendor = "kilo"
- BASE_URL = https://api.kilo.ai/api/gateway; KEY_ENVS = ("KILO_API_KEY", "KILOCODE_API_KEY")
- Gateway speaks OpenAI Chat Completions; replies stream via delta.content, delta.reasoning chunks are dropped
- Auto Kilo routes (kilo-auto/efficient, kilo-auto/free) select a model per request
- create(model, config) instantiates KiloProvider with the kilo API key and optional base URL

## Concepts
- OpenAI-compatible provider
- Kilo Code gateway
- API key authentication
- streaming delta.content vs delta.reasoning

## Files
- `src/freefall/providers/kilo.py`

_Importance: 5 · Confidence: 1_
