---
type: CommandRun
title: Benchmark free LLM models on kilo and nous providers
description: Ran bench_free_models.py for kilo and nous providers against example prompts
resource: agentmemory://observation/obs_muo22jga_d1bd9f0bd0e8
tags: ["LLM benchmarking", "free model evaluation", "model provider testing", "inference latency measurement", "commandrun"]
timestamp: 2026-09-30T12:02:26.167456+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

Ran a benchmark script to evaluate free language models across kilo and nous providers using a shared prompts file. The command executed sequentially, tailing the last 30 lines of output and saving full JSON results to /tmp. Output shows mixed success rates with response times ranging from under a second to over 27 seconds, providing comparative performance data for free model selection.

## Facts
- Executed bench_free_models.py with --provider kilo and --provider nous
- Prompts sourced from ~/.hermes/skills/mlops/free-model-benchmark/references/example_prompts.txt
- Results saved to /tmp/kilo_bench.json and /tmp/nous_bench.json
- Kilo provider tested models including inclusionai/ling-3.0-flash-sante, qwen/qwen3.8-27b, nvidia/nemotron variants, cohere/north-mini-code, stepfun/step-3.7-flash
- Nous provider discovered 9 free models including stealth/space-bunny-alpha, inclusionai/ling-3.0-flash-sante, poolside/laguna variants, meituan/longcat variants, upstage/solar-pro4
- Results show per-model latency (0.2s-27.6s), input/output token counts, and OK/FAIL status per prompt
- Some models failed with in=None out=None (e.g., liquid/lfm-2.5-2.6b, thinkingmachines/inkling-small, poolside/laguna-xs-2.1)

## Concepts
- LLM benchmarking
- free model evaluation
- model provider testing
- inference latency measurement

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`
- `~/.hermes/skills/mlops/free-model-benchmark/references/example_prompts.txt`
- `/tmp/kilo_bench.json`
- `/tmp/nous_bench.json`

_Importance: 4 · Confidence: 1_
