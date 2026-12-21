---
type: CommandRun
title: Inspected Hermes model and auxiliary compression config
description: Checked ~/.hermes/config.yaml for default model and auxiliary settings
resource: agentmemory://observation/obs_muo10vkp_6a88494be718
tags: ["Hermes configuration", "model routing", "auxiliary compression", "Kilo API gateway", "Apple FM local endpoint", "commandrun"]
timestamp: 2026-09-30T11:33:08.950713+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

A terminal command inspected ~/.hermes/config.yaml to identify the primary model configuration and auxiliary settings. The main model routes through Kilo, while the compression auxiliary uses a local Apple FM-compatible endpoint at localhost:8001.

## Facts
- Main model block at config.yaml lines 65-71: default kilo-auto/efficient, provider kilocode, base_url https://api.kilo.ai/api/gateway, ollama_num_ctx 65536, api_key ${KILOCODE_API_KEY}, api_mode chat_completions.
- Auxiliary vision block at lines 318-323: provider kilocode, model stepfun/step-3.7-flash:free, timeout 120, download_timeout 30.
- Auxiliary compression block at lines 324-328: provider apple-fm, model system, base_url http://localhost:8001/v1, timeout 120.
- Command completed with exit code 0 and no error.

## Concepts
- Hermes configuration
- model routing
- auxiliary compression
- Kilo API gateway
- Apple FM local endpoint

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
