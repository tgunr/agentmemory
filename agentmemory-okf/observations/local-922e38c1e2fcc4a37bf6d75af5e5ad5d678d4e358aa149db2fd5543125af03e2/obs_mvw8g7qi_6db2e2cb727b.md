---
type: CommandRun
title: Unset model.ollama_num_ctx in Hermes config
description: Verified removal and inspected surrounding model config in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mvw8g7qi_6db2e2cb727b
tags: ["ollama_num_ctx", "Hermes agent config", "kilocode provider gateway", "commandrun"]
timestamp: 2026-10-31T10:02:53.604334+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

The agent removed the ollama_num_ctx setting from the Hermes configuration file, likely to fix an Ollama context-length issue. The removal was verified by grep and the surrounding model configuration was inspected, showing the current provider is kilocode rather than Ollama.

## Facts
- Ran `./.hermes/bin/hermes config unset model.ollama_num_ctx` from /Users/davec/.hermes/hermes-agent; exit code 0
- Output confirmed "Unset model.ollama_num_ctx from /Users/davec/.hermes/config.yaml"
- grep for ollama_num_ctx returned GONE, confirming the key was removed
- Lines 654-662 show model config: api_key ${KILOCODE_API_KEY}, api_mode chat_completions, base_url https://api.kilo.ai/api/gateway, default kilo-auto/efficient, provider kilocode
- model_catalog enabled false with url https://hermes-agent.nousresearch.com/docs/api/model-catalog.json

## Concepts
- ollama_num_ctx
- Hermes agent config
- kilocode provider gateway

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
