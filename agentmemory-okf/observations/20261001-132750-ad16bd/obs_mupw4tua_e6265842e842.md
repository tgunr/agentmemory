---
type: CommandRun
title: Inspected local model server and model configs
description: queried /v1/models endpoint and checked hidden_size for three Qwen3 model dirs
resource: agentmemory://observation/obs_mupw4tua_e6265842e842
tags: ["model server API /v1/models", "MLX Qwen3 model configs", "safetensors model shards", "commandrun"]
timestamp: 2026-10-01T18:51:47.598607+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to verify the local model server is serving expected models and to inspect the architecture config of three Qwen3 model directories. The /v1/models endpoint is reachable and returns 4 models including the Qwen3.8-27B. The 27B model directory contains split safetensors weights. Notably, the 27B config.json lacks hidden_size/num_hidden_layers keys while the 14B and 8B configs expose them normally.

## Facts
- GET http://127.0.0.1:8000/v1/models returned HTTP 200 with 4 models: Qwen/Qwen3.8-27B, mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- 27B model directory /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/ exists with 4 model shard safetensors files totaling ~14.9GB plus config.json, chat_template.jinja, merges.txt
- config.json hidden_size: Qwen3.8-27B-tq4-g64 hidden=None layers=None; qwen3-14b-tq4 hidden=5120 layers=40; qwen3-8b-tq4 hidden=4096 layers=36

## Concepts
- model server API /v1/models
- MLX Qwen3 model configs
- safetensors model shards

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/config.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/config.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/config.json`

_Importance: 5 · Confidence: 1_
