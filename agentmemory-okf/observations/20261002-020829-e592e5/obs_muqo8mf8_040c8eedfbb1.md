---
type: file_edit
title: Switch Hermes model config from local turboquant to kilo cloud
description: Updated /Users/davec/.hermes/profiles/default/config.yaml model section
resource: agentmemory://observation/obs_muqo8mf8_040c8eedfbb1
tags: ["LLM model configuration", "provider switching", "YAML config", "AI gateway", "設定ファイル変更", "file_edit"]
timestamp: 2026-10-02T07:58:33.858236+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 6
confidence: 1
---
# Summary

The Hermes default profile configuration was patched to switch from a locally-hosted turboquant MLX model to the remote kilo cloud provider. This updates the model name, provider, base URL, and context window size in config.yaml, migrating inference from local execution to the kilo.ai API gateway.

## Facts
- Changed model default from /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 to kilo-auto/free
- Changed provider from turboquant to kilocode
- Changed base_url from http://127.0.0.1:8000/v1 to https://api.kilo.ai/api/gateway
- Changed context_length from 131072 to 256000
- _config_version is 46; patch succeeded with lint status ok
- Warning: config.yaml was last read with pagination; remaining pages should be read before overwriting

## Concepts
- LLM model configuration
- provider switching
- YAML config
- AI gateway
- 設定ファイル変更

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 6 · Confidence: 1_
