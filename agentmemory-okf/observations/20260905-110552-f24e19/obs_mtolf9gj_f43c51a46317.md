---
type: CommandRun
title: Explore model storage directories
description: Listing available diffusion and MLX models on external volumes
resource: agentmemory://observation/obs_mtolf9gj_f43c51a46317
tags: ["CoreML", "MLX", "Stable Diffusion", "Quantization", "Qwen models", "commandrun"]
timestamp: 2026-09-05T16:24:30.105154+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The user executed a multi-part command to audit the contents of several model storage paths. This helps identify available pre-compiled CoreML diffusion models and quantized MLX LLMs for upcoming tasks.

## Facts
- Diffusion models located in /Volumes/AI/hf-diffusion-models/ include several CoreML stable-diffusion-2-1 and 2.0 variants with split einsum compilation.
- The /Volumes/AI/cache/ directory contains a huggingface subdirectory.
- The /Volumes/AI/models/macmlx/ directory contains several quantized models: llama-3.2-1b-tq3, qwen2.5-0.5b-tq3, and various Qwen3/3.5 models (0.6B to 32B) in 4-bit format.

## Concepts
- CoreML
- MLX
- Stable Diffusion
- Quantization
- Qwen models

## Files
- `/Volumes/AI/hf-diffusion-models/`
- `/Volumes/AI/cache/`
- `/Volumes/AI/models/macmlx/`

_Importance: 3 · Confidence: 1_
