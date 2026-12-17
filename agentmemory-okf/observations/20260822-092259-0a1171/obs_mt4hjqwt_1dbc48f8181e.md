---
type: CommandRun
title: Benchmark Results Aggregation and Analysis
description: Processing model performance data for hy3, solar-pro4, and ox-alpha
resource: agentmemory://observation/obs_mt4hjqwt_1dbc48f8181e
tags: ["LLM benchmarking", "domain knowledge evaluation", "model comparison", "commandrun"]
timestamp: 2026-08-22T14:40:37.370646+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The user executed a script to aggregate benchmark results from JSON files, merging timing data and model outputs. The script generated a comparison table evaluating correctness, nuance, and domain awareness across three different models.

## Facts
- Models compared: tencent/hy3:free, upstage/solar-pro4:free, stealth/ox-alpha
- Test prompts covered: conceptual impact of skill sets (P1), TUI navigation (P2), and Hermes domain knowledge (P3)
- tencent/hy3:free outperformed others in domain knowledge (Hermes-aware) and conceptual accuracy
- upstage/solar-pro4:free failed the conceptual question and lacked Hermes familiarity
- Results were consolidated and saved to /tmp/free_bench_final.json

## Concepts
- LLM benchmarking
- domain knowledge evaluation
- model comparison

## Files
- `/tmp/free_bench_results.json`
- `/tmp/hy3_answers.json`
- `/tmp/free_bench_final.json`

_Importance: 5 · Confidence: 1_
