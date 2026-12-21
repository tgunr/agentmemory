---
type: FileRead
title: Nous Inference API free-model reference loaded
description: Skill reference snapshot dated 2026-08-22
resource: agentmemory://observation/obs_mto340xk_11602a0a80fa
tags: ["Nous Inference API", "free-tier LLM models", "model catalog discovery", "LLM benchmark", "Cloudflare 1010", "include_reasoning", "reasoning_effort", "Hermes agent memory", "fileread"]
timestamp: 2026-09-05T07:51:52.756730+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 4
confidence: 1
---
# Summary

The agent loaded the nous-inference-api skill reference, a 2026-08-22 snapshot of the free-tier model catalog. It documents seven free models and a 3-way benchmark showing Tencent Hy3 strongest, plus two scripting pitfalls that caused empty runs.

## Facts
- Snapshot is dated 2026-08-22 and was pulled live from GET /v1/models on inference-api.nousresearch.com; the catalog has 373 models and exactly 7 are free with pricing.prompt == 0 and pricing.completion == 0.
- Meituan LongCat 2.0: 1.6T total / 48B active MoE, 1M context, text input, reasoning on by default and toggleable, tools.
- Ox Alpha stealth: undisclosed params, 1M context, text+image+video input, mandatory reasoning with max default, tools/json.
- Upstage Solar Pro 4: undisclosed params, 524K context, text input, no reasoning, tools/json.
- Poolside Laguna S 2.1: 118B total / 8B active, 262K context, text input, no reasoning, tools.
- Poolside Laguna XS 2.1: 33B-A3B, 262K context, text input, no reasoning, tools.
- Tencent Hy3: 295B total / 21B active MoE, 262K context, text input, reasoning high/low/none with high default, tools/json.
- StepFun Step 3.7 Flash: 196B MoE plus vision, 262K context, text+image+video input, mandatory reasoning with medium default, tools/json.
- Only Ox Alpha and Step 3.7 Flash accept image/video natively; no model metadata exposes a knowledge cutoff; free-tier rate limits are not exposed in /v1/models and the portal says standard rate limits.
- The 3-way benchmark used real prompts from ~/.hermes state.db with tencent/hy3:free, upstage/solar-pro4:free, and stealth/ox-alpha; Hy3 was fastest and the only model accurate on all three, including the Hermes-domain prompt, while Solar Pro 4 made a concrete P1 error and lacked Hermes knowledge on P3; Ox Alpha was correct/nuanced on P1 and P3 and fastest/clarifying on P2, but P2 was ambiguous and weak.
- Benchmark timings/lengths: P1 Hy3 11s/242w, Solar 17s/361w, Ox 19s/355w; P2 10s/12s/9s; P3 11s/14s/14s.
- Two scripting gotchas caused empty runs: Cloudflare 1010 without a browser UA, and Hy3 returning content: null under include_reasoning plus any reasoning_effort; see SKILL.md Pitfalls 1 and 2.

## Concepts
- Nous Inference API
- free-tier LLM models
- model catalog discovery
- LLM benchmark
- Cloudflare 1010
- include_reasoning
- reasoning_effort
- Hermes agent memory

## Files
- `references/nous-free-models.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api/references/nous-free-models.md`

_Importance: 4 · Confidence: 1_
