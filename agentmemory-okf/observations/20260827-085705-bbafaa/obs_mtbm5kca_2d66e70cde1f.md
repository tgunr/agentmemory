---
type: discovery
title: Skill Discovery: turboquant-mlx-serving
description: Technical documentation for TurboQuant-MLX model serving under Hermes
resource: agentmemory://observation/obs_mtbm5kca_2d66e70cde1f
tags: ["TurboQuant-MLX", "QJL Correction Kernel Deadlock", "Metal Buffer Cache", "KV Cache quantization", "Hermes model serving", "discovery"]
timestamp: 2026-08-27T14:23:56.977915+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 7
confidence: 1
---
# Summary

Discovered the documentation for the turboquant-mlx-serving skill. This provides critical troubleshooting steps for common deadlock and memory issues encountered when serving quantized models using the TurboQuant-MLX framework.

## Facts
- The skill covers installing and extending TurboQuant-MLX quantized models via /tqNN model paths.
- Common hang pattern 1: QJL Correction Kernel Deadlock. Fix: Set `fast=True` in `load_turboquant` call in `serve.py`.
- Common hang pattern 2: TurboQuantKVCache.__init__ Deadlock. Fix: Avoid KV quantization flags (`--kv-k-bits`, etc.) as they trigger a synchronous Metal eval deadlock.
- Common hang pattern 3: Metal Buffer Cache Limit. Fix: Explicitly set `--metal-cache-limit-gb` to prevent unbounded prompt cache growth.

## Concepts
- TurboQuant-MLX
- QJL Correction Kernel Deadlock
- Metal Buffer Cache
- KV Cache quantization
- Hermes model serving

## Files
- `turboquant-mlx/serve.py`

_Importance: 7 · Confidence: 1_
