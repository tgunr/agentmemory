---
type: file_edit
title: Updated Hermes ollama config to use kilocode provider
description: Switched model config from local turboquant to kilocode remote API
resource: agentmemory://observation/obs_muqo8mgk_6c40d9985d10
tags: ["YAML configuration patch", "model provider switching", "Hermes ollama profile", "file_edit"]
timestamp: 2026-10-02T07:58:33.906777+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The Hermes ollama profile configuration was patched to switch from a local turboquant MLX model setup to the remote kilocode API provider. Five model fields were updated including provider, base_url, api_key, default model, and context window size. The edit succeeded with lint status ok.

## Facts
- Changed provider from turboquant to kilocode
- Changed base_url from http://localhost:8000/v1 to https://api.kilo.ai/api/gateway
- Changed api_key from not-needed to ${KILOCODE_API_KEY}
- Changed default model from local path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 to kilo-auto/free
- Reduced ollama_num_ctx from 131072 to 65536
- Patch applied successfully to /Users/davec/.hermes/profiles/ollama/config.yaml
- Warning issued: config.yaml was previously read with offset/limit pagination (partial view)

## Concepts
- YAML configuration patch
- model provider switching
- Hermes ollama profile

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
