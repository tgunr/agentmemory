---
type: CommandRun
title: Checked active LLM model configuration via terminal
description: Inspected global config.yaml and current-model marker file
resource: agentmemory://observation/obs_mta93duz_3d73591ea098
tags: ["LLM model configuration", "turboquant provider", "model marker file", "commandrun"]
timestamp: 2026-08-26T15:30:34.086983+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify which LLM model is currently active by reading the model block from ~/.hermes/config.yaml and the current-model marker file. Both sources confirm qwen3-14b-tq4 served by the turboquant provider at localhost:8000 is the active model, ensuring configuration consistency.

## Facts
- Global config model block: default=/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider=turboquant, base_url=http://127.0.0.1:8000/v1, context_length=131072, ollama_num_ctx=65536
- Marker file /Users/davec/.hermes/turboquant-current-model contains /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Providers section includes ollama-launch with api http://127.0.0.1:11434/v1 and default_model gemma4:12b-mlx
- Command exit code was 0 with no errors

## Concepts
- LLM model configuration
- turboquant provider
- model marker file

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 3 · Confidence: 1_
