---
type: CommandRun
title: Run free model benchmark
description: Executing MLOps benchmarking script for Kilo free models
resource: agentmemory://observation/obs_mt4jbges_15ef81c64921
tags: ["MLOps benchmarking", "LLM evaluation", "model performance", "commandrun"]
timestamp: 2026-08-22T15:30:09.744056+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 5
confidence: 1
---
# Summary

The user ran a benchmarking script to evaluate the performance of various free Kilo models using specific prompts. Most models completed successfully, but the thinkingmachines/inkling series experienced total failures.

## Facts
- Command executed: python3 scripts/bench_kilo_free_models.py
- Tested 14 concrete free Kilo models against 3 prompts
- Output saved to /tmp/kilo_free_bench.json
- Models like stepfun/step-3.7-flash:free, tencent/hy3:free, and nvidia/nemotron-3.5-lightning:free were evaluated
- thinkingmachines/inkling-small:free and thinkingmachines/inkling:free failed all prompts

## Concepts
- MLOps benchmarking
- LLM evaluation
- model performance

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_kilo_free_models.py`
- `~/.hermes/skills/mlops/free-model-benchmark/references/example_prompts.txt`
- `/tmp/kilo_free_bench.json`

_Importance: 5 · Confidence: 1_
