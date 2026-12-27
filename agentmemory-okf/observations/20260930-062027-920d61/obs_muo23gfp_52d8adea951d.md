---
type: CommandRun
title: Benchmark rankings for KILO and NOUS model suites
description: Parsed /tmp/kilo_bench.json and /tmp/nous_bench.json to rank models by success rate and average latency
resource: agentmemory://observation/obs_muo23gfp_52d8adea951d
tags: ["benchmark JSON aggregation", "model pass rate", "average latency", "model ranking", "KILO benchmark", "NOUS benchmark", "commandrun"]
timestamp: 2026-09-30T12:03:08.915127+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 6
confidence: 1
---
# Summary

A Python script parsed two benchmark result files and ranked models by success count and average runtime. inclusionai/ling-3.0-flash-sante:free was perfect and fastest in KILO, while several models had mixed or zero success; these results are useful for model selection.

## Facts
- The command ran a Python heredoc that loaded /tmp/kilo_bench.json and /tmp/nous_bench.json, computed each model's ok count over prompt count and mean seconds, then sorted by success fraction descending and average time ascending.
- The command exited with code 0 and printed separate KILO and NOUS rankings.
- KILO perfect 3/3 models: inclusionai/ling-3.0-flash-sante:free avg 2.5s; stealth/space-bunny-alpha avg 3.6s; stepfun/step-3.7-flash:free avg 4.9s; dots-studio/dots-3-note-preview:free avg 5.9s; cohere/north-mini-code:free avg 9.6s; nvidia/nemotron-3-super-120b-a12b:free avg 10.7s; nvidia/nemotron-3.5-lightning:free avg 14.1s.
- KILO partial results: poolside/laguna-s-2.1:free 2/3 avg 6.0s; nvidia/nemotron-3-ultra-550b-a55b:free 2/3 avg 18.6s.
- KILO low-success models: liquid/lfm-2.5-2.6b:free 1/3 avg 1.3s; poolside/laguna-xs-2.1:free 1/3 avg 2.0s; qwen/qwen3.8-27b:free 1/3 avg 3.5s; thinkingmachines/inkling-small:free 0/3 avg 0.7s.
- NOUS perfect 3/3 models: inclusionai/ling-3.0-flash-sante:free avg 4.8s; stealth/space-bunny-alpha avg 8.2s; meituan/longcat-2.5-preview:free avg 15.2s; upstage/solar-pro4:free avg 15.5s; poolside/laguna-xs-2.1:free avg 15.7s.
- NOUS partial results: stepfun/step-3.7-flash:free 2/3 avg 5.7s; poolside/laguna-s-2.1:free 2/3 avg 9.9s.
- NOUS failure models: meituan/longcat-2.0:free 0/3 avg 0.2s; inclusionai/ling-3.0-flash-fin:free 0/3 avg 7.2s.
- Cross-benchmark differences: inclusionai/ling-3.0-flash-sante:free was 3/3 in both and fastest in KILO; stepfun/step-3.7-flash:free was 3/3 in KILO but 2/3 in NOUS; poolside/laguna-xs-2.1:free was 1/3 in KILO but 3/3 in NOUS.

## Concepts
- benchmark JSON aggregation
- model pass rate
- average latency
- model ranking
- KILO benchmark
- NOUS benchmark

## Files
- `/tmp/kilo_bench.json`
- `/tmp/nous_bench.json`

_Importance: 6 · Confidence: 1_
