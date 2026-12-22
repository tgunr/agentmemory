---
type: FileRead
title: Read Hermes Ollama config.yaml (lines 55-114)
description: partial read of 1031-line profile config at /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9wf48u_bf2c1e44edf3
tags: ["YAML configuration", "AI model provider config", "Hermes profiles", "MLX models", "agent personalities", "fileread"]
timestamp: 2026-08-26T09:35:46.491910+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read a slice of the Hermes Ollama profile YAML config, revealing local MLX model provider definitions (turboquant, turboquant8) and agent personality prompts. The file is much larger than the visible slice and continues at offset 115.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total lines: 1031; file size: 26328 bytes; read was truncated at line 114
- turboquant provider: api http://127.0.0.1:8000/v1, default model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, context_length 131072
- turboquant8 provider: same local API, default model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4, context_length 131072
- Agent personalities defined include catgirl, concise, creative, helpful, hype, kawaii, and noir
- Agent settings: max_turns 150, gateway_timeout 1800, tool_use_enforcement auto, environment_probe true
- Toolsets configured: hermes-cli, web; fallback_providers empty

## Concepts
- YAML configuration
- AI model provider config
- Hermes profiles
- MLX models
- agent personalities

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
