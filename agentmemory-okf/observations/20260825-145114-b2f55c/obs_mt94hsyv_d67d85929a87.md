---
type: CommandRun
title: Plan Qwen3-8B: unquantized fits resident, 21.94 GB peak
description: Ran turboquant_mlx.plan for Qwen/Qwen3-8B and checked disk free on /Users/davec
resource: agentmemory://observation/obs_mt94hsyv_d67d85929a87
tags: ["TurboQuant plan CLI", "Qwen3-8B model memory projection", "Metal working set ceiling", "KV cache quantization (kv-bits)", "safetensors parsing", "HuggingFace Hub anonymous access", "prefill workspace estimate", "disk space check", "commandrun"]
timestamp: 2026-08-25T20:34:02.596187+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Ran the turboquant plan tool for Qwen/Qwen3-8B (unquantized) using the project venv at /Users/davec/MCP_Local/turboquant-mlx/.venv. The planner reports the model fits fully resident: peak 21.94 GB of 30.92 GB usable at 16k context, with 8.98 GB headroom under the 26.80 GB Metal working set ceiling, and recommends --kv-bits 8 to halve the 2.42 GB KV cache. Disk headroom on the data volume is tight (96 GB free, 95% used), which matters for downloading weights or writing a ~4 GB TQ4 quantized copy.

## Facts
- Command: VENV=/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; ran `python -m turboquant_mlx.plan --model Qwen/Qwen3-8B`
- HF Hub request was anonymous; warning: set HF_TOKEN for higher rate limits/faster downloads
- Safetensors parse: 5 files parsed successfully (11.74 it/s at completion)
- Model type: qwen3 (unquantized); exact weights 16.38 GB
- Machine ceilings: Metal working set 26.80 GB (the real ceiling), system RAM 34.36 GB, 30.92 GB usable
- Projection at 16,384 context tokens: weights 16.38 GB + KV cache 2.42 GB (144.0 KB/token, all layers full-attention) + prefill workspace 2.15 GB (at --prefill-step-size 2048) + runtime reserve 1.00 GB = peak 21.94 GB, 8.98 GB headroom
- Verdict: RESIDENT — fits fully in memory; recommended --kv-bits 8 (KV over 1 GB, halves it)
- Rough TQ4 expectation noted by user: 8B * 0.5 bytes ≈ 4 GB + overhead
- Disk: /System/Volumes/Data 1858 GB total, 1710 GB used, 96 GB free, 95% capacity

## Concepts
- TurboQuant plan CLI
- Qwen3-8B model memory projection
- Metal working set ceiling
- KV cache quantization (kv-bits)
- safetensors parsing
- HuggingFace Hub anonymous access
- prefill workspace estimate
- disk space check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
