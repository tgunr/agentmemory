---
type: CommandRun
title: Global hermes config uses nous/hy3-free, not qwen3-14b
description: Inspected ~/.hermes/config.yaml model block and turboquant provider settings
resource: agentmemory://observation/obs_mta7cwnc_b2a4a493788a
tags: ["LLM model configuration", "turboquant provider", "Hermes config", "commandrun"]
timestamp: 2026-08-26T14:41:59.108964+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The terminal inspection of ~/.hermes/config.yaml confirms the active global model is nous/hy3-free served by turboquant on localhost port 8000, not qwen3-14b. However, the turboquant provider section references local qwen3-14b-tq4 model files and includes tq_switch.sh scripts to switch between 8B, 14B, and 27B model variants, indicating the infrastructure exists to change models but hasn't been applied yet.

## Facts
- default model: nous/hy3-free
- provider: turboquant
- base_url: http://127.0.0.1:8000/v1
- ollama_num_ctx: 65536
- turboquant default_model references /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 at line 110
- tq_switch.sh scripts exist for switching 8B, 14B, and 27B model variants

## Concepts
- LLM model configuration
- turboquant provider
- Hermes config

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
