---
type: Search
title: Found Qwen3-14B-TQ4 context length config values
description: Search for context length settings in the qwen3-14b-tq4 model directory
resource: agentmemory://observation/obs_mt94whlg_d317814ef07a
tags: ["context length", "max_position_embeddings", "model_max_length", "Qwen3 model configuration", "search"]
timestamp: 2026-08-25T20:45:27.698269+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 2
confidence: 1
---
# Summary

A search of the qwen3-14b-tq4 model directory returned two configuration entries related to context length. The model's positional embedding limit is 40960 tokens, while the tokenizer reports a maximum length of 131072 tokens. This discrepancy may matter for inference or training setup decisions.

## Facts
- config.json line 17 contains "max_position_embeddings": 40960
- tokenizer_config.json line 25 contains "model_max_length": 131072
- Search pattern was "context_length|max_position_embeddings|model_max_length" with content output mode

## Concepts
- context length
- max_position_embeddings
- model_max_length
- Qwen3 model configuration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/config.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/tokenizer_config.json`

_Importance: 2 · Confidence: 1_
