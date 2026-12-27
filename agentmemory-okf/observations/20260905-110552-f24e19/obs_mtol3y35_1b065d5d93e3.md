---
type: CommandRun
title: Inspect MLX model directory sizes and contents
description: Checked shared model store at /Volumes/AI/models/macmlx
resource: agentmemory://observation/obs_mtol3y35_1b065d5d93e3
tags: ["MLX models", "model storage", "disk usage", "commandrun"]
timestamp: 2026-09-05T16:15:42.144551+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the shared MLX model store to determine disk usage of Qwen3.5-9B-MLX-4bit and enumerate all available models. The target model is 5.6G, and the store holds nine model variants ranging from 0.5B to 32B parameters.

## Facts
- Qwen3.5-9B-MLX-4bit model occupies 5.6G on disk
- Shared model directory contains 9 model folders under /Volumes/AI/models/macmlx
- Available models: llama-3.2-1b-tq3, qwen2.5-0.5b-tq3, Qwen3-0.6B-4bit, Qwen3-1.7B-4bit, Qwen3-4B-4bit, Qwen3-8B-4bit, Qwen3-14B-4bit, Qwen3-32B-4bit, Qwen3.5-9B-MLX-4bit

## Concepts
- MLX models
- model storage
- disk usage

## Files
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit`

_Importance: 3 · Confidence: 1_
