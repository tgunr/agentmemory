---
type: CommandRun
title: Verified Hermes /model listing matches live server models
description: Ran Python script reading Hermes ollama profile config and querying local server at 127.0.0.1:8000
resource: agentmemory://observation/obs_mt9xwzb0_f36d46f8f7f8
tags: ["Hermes CLI model configuration", "turboquant provider", "MLX models", "live server /v1/models endpoint", "commandrun"]
timestamp: 2026-08-26T10:17:39.513441+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The command verified that the Hermes turboquant provider configuration lists three models and that the default model matches one served by the live local server. The live server also exposes two additional MLX community models not in the turboquant provider list.

## Facts
- HERMES_HOME=/Users/davec/.hermes, HERMES_PROFILE=ollama
- turboquant provider models: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Live server models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Config read from /Users/davec/.hermes/profiles/ollama/config.yaml
- Exit code 0, no errors

## Concepts
- Hermes CLI model configuration
- turboquant provider
- MLX models
- live server /v1/models endpoint

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
