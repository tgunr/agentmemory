---
type: Search
title: Search Results: LLM Benchmarking and MLX Memory Management
description: Extracted snippets from benchmarking templates and MLOps guides
resource: agentmemory://observation/obs_mt79nudx_38ef811412ac
tags: ["unified memory", "OOM-kills", "quantization", "Apple Silicon memory management", "MLX", "benchmark orchestration", "search"]
timestamp: 2026-08-24T13:23:10.093648+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The search results provide configuration details for an LLM benchmarking orchestrator and critical operational knowledge regarding memory management on Apple Silicon. It specifically highlights how to avoid silent OOM failures when working with 14B+ models on limited RAM hardware.

## Facts
- benchmark_orchestrator.py defines a model list including qwen2.5-14b-instruct and qwen3-14b-instruct.
- On 32GB Macs, 14B models can cause silent OOM kills if fp16 + quantized sizes exceed RAM.
- Using the `--streaming` flag is a recommended fix to bound peak RAM to one layer (~few hundred MB) during conversion.
- Apple Silicon uses unified memory, which is not reflected in standard process RSS measurements.

## Concepts
- unified memory
- OOM-kills
- quantization
- Apple Silicon memory management
- MLX
- benchmark orchestration

## Files
- `/Users/davec/.hermes/skills/mlops/apple-silicon-llm-benchmarking/templates/benchmark_orchestrator.py`
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-run/SKILL.md`

_Importance: 5 · Confidence: 1_
