---
type: file_write
title: Write local LLM inference benchmarks
description: Documenting performance baselines for Qwen3 models on Apple Silicon
resource: agentmemory://observation/obs_mtbm7jx6_02c976c2cadb
tags: ["LLM inference benchmarking", "Quantization (TQ4, Q4_K_M)", "Tokens per second (tok/s)", "Peak Resident Set Size (RSS)", "Time to First Token (TTFT)", "Apple Silicon unified memory", "file_write"]
timestamp: 2026-08-27T14:25:29.752656+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Recorded performance metrics for various model quantization engines (Ollama vs TurboQuant) to serve as a regression detection baseline. The data highlights the trade-off between throughput (Ollama) and memory efficiency/TTFT (TurboQuant) on 32GB Mac hardware.

## Facts
- Hardware: Apple Silicon 32 GB unified memory (16KB page size)
- Ollama Qwen3 8B (Q4_K_M): ~12.5 tok/s, ~10.8 GB Peak RAM
- Ollama Qwen3 14B (Q4_K_M): ~7.9 tok/s, ~15.2 GB Peak RAM
- TurboQuant Qwen3 8B (TQ4): ~8.8 tok/s, ~4.2 GB Peak RAM
- TurboQuant shows significant memory footprint advantages (2.6x less RAM than Ollama 8B)
- Ollama 8B shows higher throughput (tok/s) but higher latency/buffering compared to TurboQuant's TTFT

## Concepts
- LLM inference benchmarking
- Quantization (TQ4, Q4_K_M)
- Tokens per second (tok/s)
- Peak Resident Set Size (RSS)
- Time to First Token (TTFT)
- Apple Silicon unified memory

## Files
- `references/measured-baselines.md`

_Importance: 5 · Confidence: 1_
