---
type: file_write
title: Quality rubric for free-model benchmark written
description: Created reference document at mlops/free-model-benchmark/references/rubric.md
resource: agentmemory://observation/obs_mt4i09hg_d89d4863c19b
tags: ["benchmark rubric", "model evaluation", "hallucination detection", "confabulation", "file_write"]
timestamp: 2026-08-22T14:53:27.937969+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A quality rubric Markdown file was created for benchmarking free-tier models. It defines a per-cell scoring scale from 0.0 to 2.0, flags dangerous failure modes like confident fabrication and confabulation, and records example benchmark results from 2026-08-22 with three prompts.

## Facts
- Wrote 2270 bytes to /Users/davec/.hermes/skills/mlops/free-model-benchmark/references/rubric.md
- Defines 0.0 to 2.0 scoring scale: correct+nuanced (2.0), correct (1.5), honest deflection (1.5), reasonable but hedged (1.0), confidently fabricated (0.5), confused identity (0.3), confabulated (0.0), factually wrong (0.0)
- Example results: tencent/hy3:free and poolside/laguna-s-2.1:free tied top at 1.50; stepfun/step-3.7-flash:free lowest at 0.60 for confabulating a fake "AEGIS Merge Console"; upstage/solar-pro4:free made factual error on skills/token usage question
- Reporting guidance: state N, include fabrication landmine prompt, disclose self-comparison bias, lead with objective numbers then judged quality ranking

## Concepts
- benchmark rubric
- model evaluation
- hallucination detection
- confabulation

## Files
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/references/rubric.md`

_Importance: 5 · Confidence: 1_
