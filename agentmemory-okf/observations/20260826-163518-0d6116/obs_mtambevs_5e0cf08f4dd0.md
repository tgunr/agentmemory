---
type: CommandRun
title: Inspect Hermes configuration
description: Querying config.yaml for provider and profile details
resource: agentmemory://observation/obs_mtambevs_5e0cf08f4dd0
tags: ["YAML configuration", "MLX models", "Local LLM provider", "turboquant", "commandrun"]
timestamp: 2026-08-26T21:40:43.669999+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

The user executed a Python script to parse the Hermes configuration file. This revealed the setup for the 'turboquant' provider and identified the specific local paths for the MLX-based models being used.

## Facts
- turboquant provider API endpoint is http://127.0.0.1:8000/v1
- Default turboquant model is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Available models include Qwen3.8-27B-tq4-g64 and qwen3-14b-tq4, both with 262144 context length

## Concepts
- YAML configuration
- MLX models
- Local LLM provider
- turboquant

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 4 · Confidence: 1_
