---
type: CommandRun
title: Inspect gateway process args and global model config
description: pid 81635 gateway run with external supervisor; config model block
resource: agentmemory://observation/obs_mta6o7g0_26051a27fec2
tags: ["hermes gateway", "model provider config", "turboquant", "ollama-launch", "commandrun"]
timestamp: 2026-08-26T14:22:46.702028+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

Inspected the running gateway process and the first 12 lines of ~/.hermes/config.yaml to confirm how the gateway is launched and which model/provider settings are active. The gateway is supervised externally and the active default model is nous/hy3-free via turboquant on localhost:8000, with an ollama-launch provider on localhost:11434.

## Facts
- Gateway process pid 81635 runs via hermes_cli.stderr_timestamp wrapper with error log at /Users/davec/.hermes/logs/gateway.error.log
- Inner command: /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main gateway run --replace --external-supervisor
- Global config model.default is nous/hy3-free
- Global config provider is turboquant with base_url http://127.0.0.1:8000/v1
- ollama_num_ctx is set to 65536
- providers.ollama-launch configured: api http://127.0.0.1:11434/v1, default_model gemma4:12b-mlx, discover_models false
- ollama-launch models list includes north-mini-code-1.0:mlx-nvfp4

## Concepts
- hermes gateway
- model provider config
- turboquant
- ollama-launch

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
