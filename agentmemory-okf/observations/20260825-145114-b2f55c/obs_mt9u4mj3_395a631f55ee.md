---
type: CommandRun
title: Verified model cache, TQ4 outputs, server health, and disk usage
description: Terminal environment status check on /Users/davec
resource: agentmemory://observation/obs_mt9u4mj3_395a631f55ee
tags: ["HuggingFace model cache", "MLX quantization", "model serving endpoint", "disk usage monitoring", "commandrun"]
timestamp: 2026-08-26T08:31:37.739986+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A terminal verification command confirmed the Qwen3-8B base model is present in the local HuggingFace cache, all TQ4 quantized output directories remain intact, the model serving endpoint on port 8008 is healthy (HTTP 200), and the disk is nearing capacity at 93% with 127Gi remaining.

## Facts
- Qwen3-8B base model is cached at ~/.cache/huggingface/hub/models--Qwen--Qwen3-8B
- Other cached models: BAAI bge-small-en-v1.5, mlx-community Qwen3.5-4B-MLX-4bit, Qwen3.5-9B-4bit, Qwen Qwen3-14B, Qwen Qwen3.8-27B
- TQ4 output directories intact: qwen3-8b-tq4, qwen3-14b-tq4, Qwen3.8-27B-tq4-g64
- Port 8008 inference server responding with HTTP 200 at /v1/models
- Filesystem /dev/disk3s5 at 93% usage, 127Gi free of 1.8Ti

## Concepts
- HuggingFace model cache
- MLX quantization
- model serving endpoint
- disk usage monitoring

## Files
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3-8B`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
