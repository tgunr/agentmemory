---
type: FileRead
title: Read ollama profile config (lines 60-69)
description: YAML model definitions with context lengths
resource: agentmemory://observation/obs_mt9xvrjm_d6ac12176da6
tags: ["ollama profile config", "MLX quantized models", "context length", "fileread"]
timestamp: 2026-08-26T10:16:42.800142+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read a slice of the ollama profile config showing local MLX model entries with their context window sizes. The default model points to a quantized Qwen3 14B, with a larger 27B variant available at 262k context.

## Facts
- File: /Users/davec/.hermes/profiles/ollama/config.yaml (1006 lines total)
- Provider api_key set to not-needed, default_model is turboquant-mlx-work/qwen3-14b-tq4
- Three models defined: qwen3-14b-tq4 (131072 ctx), Qwen3.8-27B-tq4-g64 (262144 ctx), qwen3-8b-tq4 (131072 ctx)

## Concepts
- ollama profile config
- MLX quantized models
- context length

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 2 · Confidence: 1_
