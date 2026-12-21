---
type: CommandRun
title: Free model benchmark smoke test completed successfully
description: Ran bench_free_models.py on upstage/solar-pro4:free and tencent/hy3:free with prompt "What is 2+2?"
resource: agentmemory://observation/obs_mt4i1ev0_44ac38cd5d90
tags: ["free model benchmarking", "LLM inference smoke test", "mlops", "commandrun"]
timestamp: 2026-08-22T14:54:21.561695+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A smoke test benchmarked two free LLMs on a simple math question. Both models completed successfully within seconds, answering "4" with 9 output tokens each. Solar-pro4 was faster (4.2s, 59 input tokens) while HY3 took 5.2s with fewer input tokens (22). Results were persisted to /tmp/smoke_results.json.

## Facts
- Command: python3 scripts/bench_free_models.py --prompts /tmp/smoke_prompts.txt --models tencent/hy3:free,upstage/solar-pro4:free --out /tmp/smoke_results.json --max-tokens 60
- upstage/solar-pro4:free: OK 4.2s in=59 out=9
- tencent/hy3:free: OK 5.2s in=22 out=9
- Both models answered correctly (9 output tokens each)
- Results saved to /tmp/smoke_results.json, exit code 0

## Concepts
- free model benchmarking
- LLM inference smoke test
- mlops

## Files
- `/tmp/smoke_results.json`
- `/tmp/smoke_prompts.txt`
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`

_Importance: 5 · Confidence: 1_
