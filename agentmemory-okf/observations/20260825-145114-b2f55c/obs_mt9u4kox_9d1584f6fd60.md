---
type: Search
title: Search turboquant config references in hermes profile
description: Searched /Users/davec/.hermes/profiles/develop/config.yaml for turboquant|tq08|tq14|tq27 patterns
resource: agentmemory://observation/obs_mt9u4kox_9d1584f6fd60
tags: ["turboquant", "MLX model configuration", "tq_switch.sh", "Hermes profile config", "search"]
timestamp: 2026-08-26T08:31:35.358801+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

A file search was performed on the Hermes development profile configuration to locate references to turboquant model configurations. The search found 9 matches across config.yaml, including the default Qwen3.8-27B-tq4-g64 model path, turboquant provider setting, and tq14/tq27 model switch commands invoking tq_switch.sh with size parameters. This indicates the environment manages TurboQuant MLX models with configurable model size switching.

## Facts
- Found 9 total matches in /Users/davec/.hermes/profiles/develop/config.yaml
- Line 2: default model path /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Line 4: provider: turboquant
- Line 80: turboquant: section header
- Line 83: default_model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Line 87: model path key /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64:
- Lines 650-655: tq14 and tq27 sections with tq_switch.sh commands for model sizes 14 and 27

## Concepts
- turboquant
- MLX model configuration
- tq_switch.sh
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
