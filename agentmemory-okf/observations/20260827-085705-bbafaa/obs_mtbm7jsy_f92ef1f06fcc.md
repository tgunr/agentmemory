---
type: file_write
title: Create benchmark harness script
description: Implementation of LLM performance measurement tool
resource: agentmemory://observation/obs_mtbm7jsy_f92ef1f06fcc
tags: ["LLM benchmarking", "TTFT (Time To First Token)", "OpenAI-compatible API", "Reasoning models", "Memory profiling (RSS)", "inference-benchmark", "file_write"]
timestamp: 2026-08-27T14:25:29.595118+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A new Python benchmark harness was written to evaluate local LLM inference performance. It is designed to handle the nuances of reasoning models where content tokens might be delayed by thinking streams.

## Facts
- The script measures Time To First Token (TTFT), tokens per second (tok/s), and peak RSS memory usage.
- Supports OpenAI-compatible endpoints like mlx_lm, Ollama, and turboquant_mlx.
- Includes logic to handle reasoning models (e.g., Qwen3) by allowing TTFT measurement of reasoning tokens or disabling thinking via engine-specific flags.
- Uses a background thread to sample peak memory (RSS) of the inference server via PID.

## Concepts
- LLM benchmarking
- TTFT (Time To First Token)
- OpenAI-compatible API
- Reasoning models
- Memory profiling (RSS)
- inference-benchmark

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/scripts/bench_harness.py`

_Importance: 5 · Confidence: 1_
