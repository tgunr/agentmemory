---
type: file_write
title: Create reasoning model TTFT documentation
description: Documenting TTFT measurement issues for Qwen3/thinking models
resource: agentmemory://observation/obs_mtbm7jva_809f45189cc0
tags: ["TTFT (Time To First Token)", "reasoning models", "inference benchmarking", "streaming deltas", "Qwen3", "file_write"]
timestamp: 2026-08-27T14:25:29.682720+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The user documented a critical issue where reasoning/thinking models skew TTFT (Time To First Token) metrics because the initial tokens contain reasoning rather than content. The document provides three specific strategies to ensure comparable benchmarking across different inference engines.

## Facts
- Qwen3 models stream a reasoning block with empty content deltas, causing standard TTFT benchmarks to record null values.
- Fix 1: Disable thinking via chat_template_kwargs (TurboQuant/mlx-lm) or think: false (Ollama).
- Fix 2: Use --ttft-mode any to record the first non-empty reasoning or content token.
- Fix 3: Use round-trip total_s timing when streaming is buffered/unreliable.
- Observed on 32GB Mac: Ollama 8B often buffers the entire answer, making round-trip timing the only stable signal.

## Concepts
- TTFT (Time To First Token)
- reasoning models
- inference benchmarking
- streaming deltas
- Qwen3

## Files
- `references/reasoning-model-ttft.md`

_Importance: 5 · Confidence: 1_
