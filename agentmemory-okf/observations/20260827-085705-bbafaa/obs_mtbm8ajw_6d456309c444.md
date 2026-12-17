---
type: file_edit
title: Update benchmarking documentation
description: Enhancing SKILL.md with reasoning model TTFT fixes and references
resource: agentmemory://observation/obs_mtbm8ajw_6d456309c444
tags: ["LLM benchmarking", "TTFT (Time To First Token)", "Reasoning models", "Inference performance", "tok/s", "peak-RSS", "file_edit"]
timestamp: 2026-08-27T14:26:04.265631+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

The documentation for the local LLM inference benchmark was updated to include critical information about handling TTFT masking in reasoning models. It also adds links to technical references and baseline measurement tables.

## Facts
- Added support details for reasoning-model TTFT masking in `scripts/bench_harness.py`.
- New flags introduced: `--thinking off --engine ollama|mlx` and `--ttft-mode content|any`.
- Added reference to `references/reasoning-model-ttft.md` regarding Qwen3 thinking streams.
- Added reference to `references/measured-baselines.md` for regression detection via tok/s and peak-RSS.

## Concepts
- LLM benchmarking
- TTFT (Time To First Token)
- Reasoning models
- Inference performance
- tok/s
- peak-RSS

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/SKILL.md`

_Importance: 4 · Confidence: 1_
