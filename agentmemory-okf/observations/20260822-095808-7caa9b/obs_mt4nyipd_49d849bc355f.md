---
type: CommandRun
title: Run smoke benchmarks for Nous and Kilo providers
description: Testing free model inference via bench_free_models.py
resource: agentmemory://observation/obs_mt4nyipd_49d849bc355f
tags: ["MLOps", "model benchmarking", "smoke testing", "free model inference", "commandrun"]
timestamp: 2026-08-22T17:40:04.262599+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 4
confidence: 1
---
# Summary

A smoke test was performed using a simple math prompt to verify the functionality of the free model benchmarking script across different providers. Both the Nous and Kilo provider integrations responded successfully.

## Facts
- Command executed in ~/.hermes/skills/mlops/free-model-benchmark
- Tested provider 'nous' with model 'tencent/hy3:free' (5.9s)
- Tested provider 'kilo' with model 'nvidia/nemotron-3-ultra-550b-a55b:free' (1.4s)
- Results saved to /tmp/smoke_nous.json and /tmp/smoke_kilo.json

## Concepts
- MLOps
- model benchmarking
- smoke testing
- free model inference

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`
- `/tmp/smoke_nous.json`
- `/tmp/smoke_kilo.json`

_Importance: 4 · Confidence: 1_
