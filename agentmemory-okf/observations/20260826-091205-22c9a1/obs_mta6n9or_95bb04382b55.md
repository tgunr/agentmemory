---
type: CommandRun
title: Checked live model endpoints and default Hermes config
description: Port 8000 is serving models; port 8083 is empty; default config has no model key
resource: agentmemory://observation/obs_mta6n9or_95bb04382b55
tags: ["model serving", "OpenAI-compatible API", "Hermes profile config", "commandrun"]
timestamp: 2026-08-26T14:22:02.953388+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The command verified that three models are available through the OpenAI-compatible endpoint on port 8000, while port 8083 has no visible models. It also showed that the default Hermes profile config does not define a top-level model key in its first lines.

## Facts
- http://127.0.0.1:8000/v1/models returns mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- http://127.0.0.1:8083/v1/models returned no model data
- ~/.hermes/profiles/default/config.yaml begins with command_allowlist and quick_commands, not a model block
- No top-level model: key was found in ~/.hermes/profiles/default/config.yaml

## Concepts
- model serving
- OpenAI-compatible API
- Hermes profile config

## Files
- `~/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
