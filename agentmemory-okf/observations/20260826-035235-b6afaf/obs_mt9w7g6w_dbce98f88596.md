---
type: Search
title: Found Qwen3 model path references in Hermes config
description: Searched develop config.yaml for Qwen3 model identifiers
resource: agentmemory://observation/obs_mt9w7g6w_dbce98f88596
tags: ["model configuration", "Hermes profile config", "Qwen3 MLX model path", "search"]
timestamp: 2026-08-26T09:29:48.725643+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A search across the Hermes develop profile configuration located three references to the Qwen3.8-27B-tq4-g64 model at the local MLX model directory, used as the default model, default_model setting, and a model entry key. No references to qwen3-14b were found.

## Facts
- Searched /Users/davec/.hermes/profiles/develop/config.yaml for pattern "Qwen3.8-27B-tq4-g64|qwen3-14b"
- Found 3 matches, all for Qwen3.8-27B-tq4-g64 at model path /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Matches at lines 2 (default), 83 (default_model), and 87 (model entry key)
- No matches found for qwen3-14b pattern

## Concepts
- model configuration
- Hermes profile config
- Qwen3 MLX model path

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
