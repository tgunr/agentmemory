---
type: Search
title: Searched Hermes config for turboquant8 model entry
description: Searched pattern "turboquant8" in /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt9vii5o_d045d5becfb1
tags: ["YAML configuration", "local LLM model endpoint", "Hermes profile config", "MLX model serving", "search"]
timestamp: 2026-08-26T09:10:24.871556+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A file search located the turboquant8 model configuration in the Hermes develop profile YAML. The entry defines a local OpenAI-compatible API endpoint on port 8008 with no API key required, pointing to a Qwen3-8B-tq4 model with 131k context length. A separate TurboQuant 27B MLX model entry also exists in the same file.

## Facts
- Found turboquant8 section at lines 89-96 in config.yaml
- turboquant8 api endpoint: http://127.0.0.1:8008/v1
- turboquant8 api_key: not-needed
- turboquant8 default_model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- turboquant8 model context_length: 131072
- Also found separate TurboQuant 27B (MLX) entry at lines 85-88
- Total match count: 15

## Concepts
- YAML configuration
- local LLM model endpoint
- Hermes profile config
- MLX model serving

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
