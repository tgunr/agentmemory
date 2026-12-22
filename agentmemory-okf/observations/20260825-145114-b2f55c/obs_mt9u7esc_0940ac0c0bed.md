---
type: CommandRun
title: Removed Qwen3 HuggingFace model caches
description: Disk cleanup in /Users/davec
resource: agentmemory://observation/obs_mt9u7esc_0940ac0c0bed
tags: ["HuggingFace cache cleanup", "rm -rf recursive deletion", "disk space management", "commandrun"]
timestamp: 2026-08-26T08:33:47.674060+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Executed a recursive delete command to remove three Qwen3 model directories from the HuggingFace cache under /Users/davec/.cache/huggingface/hub. Disk usage did not change before or after, showing 127Gi available at 93% capacity. Remaining cache entries include BAAI and mlx-community models, while TQ4 quantized outputs in /Users/davec/MCP_Local were verified as still present.

## Facts
- Command deleted ~/.cache/huggingface/hub/models--Qwen--Qwen3-8B, Qwen3-14B, and Qwen3.8-27B using rm -rf
- Disk usage unchanged before and after: 127Gi available, 93% used on /dev/disk3s5
- Remaining HF cache directories: BAAI bge-small-en-v1.5, mlx-community Qwen3.5-4B-MLX-4bit, Qwen3.5-9B-4bit
- TQ4 output directories still present: qwen3-8b-tq4, qwen3-14b-tq4, Qwen3.8-27B-tq4-g64
- Command exit code 0; flagged as recursive delete and auto-approved by smart approval

## Concepts
- HuggingFace cache cleanup
- rm -rf recursive deletion
- disk space management

## Files
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3-8B`
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3-14B`
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3.8-27B`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
