---
type: CommandRun
title: Hermes status and config verification
description: Post-operation check confirming cloud provider, model, and serve state
resource: agentmemory://observation/obs_mta7mzba_d056d27c5617
tags: ["Hermes CLI", "model configuration", "provider configuration", "configuración de modelo", "commandrun"]
timestamp: 2026-08-26T14:49:49.122917+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Verified the final state of the Hermes CLI after operations: the active model is kilocode/tencent/hy3:free with Kilo Code provider, the local serve instance is down as expected, and the global config file reflects the same cloud model settings with a 128k context length.

## Facts
- Model: kilocode/tencent/hy3:free
- Provider: Kilo Code
- Serve on http://127.0.0.1:8000/v1/models is down
- Global config model block: default=kilocode/tencent/hy3:free, provider=kilocode, base_url="", context_length=128000, ollama_num_ctx=65536
- Command exit code: 0

## Concepts
- Hermes CLI
- model configuration
- provider configuration
- configuración de modelo

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
