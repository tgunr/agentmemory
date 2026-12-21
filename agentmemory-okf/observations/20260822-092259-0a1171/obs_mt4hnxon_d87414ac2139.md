---
type: file_write
title: Wrote Nous Inference free-model reference and benchmark
description: Skill reference for autonomous-ai-agents / nous-inference-api
resource: agentmemory://observation/obs_mt4hnxon_d87414ac2139
tags: ["Nous Inference API", "free model catalog", "LLM benchmark", "skill documentation", "Cloudflare 1010", "reasoning_effort", "file_write"]
timestamp: 2026-08-22T14:43:52.772723+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A skill reference file was written to document the seven free Nous Inference API models from a 2026-08-22 catalog snapshot plus a three-way benchmark on real user prompts. The benchmark favored Hy3 for accuracy and speed, while Solar Pro 4 showed weaker reasoning and domain knowledge. The file also records Cloudflare and reasoning handling pitfalls that caused empty runs.

## Facts
- Snapshot dated 2026-08-22, pulled from GET /v1/models on inference-api.nousresearch.com; catalog has 373 models and exactly 7 free models with prompt and completion pricing both zero.
- Free models: Meituan LongCat 2.0 (1.6T total / 48B active MoE, 1M context, text, reasoning toggleable, tools), Ox Alpha stealth (undisclosed, 1M, text plus image plus video, mandatory reasoning, tools and json), Upstage Solar Pro 4 (undisclosed, 524K, text, no reasoning, tools and json), Poolside Laguna S 2.1 (118B total / 8B active, 262K, text, no reasoning, tools), Poolside Laguna XS 2.1 (33B-A3B, 262K, text, no reasoning, tools), Tencent Hy3 (295B total / 21B active MoE, 262K, text, high/low/none reasoning with high default, tools and json), StepFun Step 3.7 Flash (196B MoE plus vision, 262K, text plus image plus video, mandatory reasoning with medium default, tools and json).
- Only Ox Alpha and Step 3.7 Flash accept image/video input natively; no model metadata exposes a knowledge cutoff, and free-tier rate limits are not exposed in /v1/models.
- 3-way benchmark used real prompts from ~/.hermes state.db with tencent/hy3:free as running model, upstage/solar-pro4:free as prior config default, and stealth/ox-alpha.
- On P1 conceptual prompt, Hy3 and Ox Alpha were correct and nuanced while Solar Pro 4 wrongly claimed no token impact. On P2 resume-within-TUI how-to, all were generic and P2 was ambiguous so results should not be over-read. On P3 Hermes agentmemory merge, Hy3 was Hermes-aware and correct, Solar Pro 4 said it was not familiar with Hermes, and Ox Alpha had no Hermes knowledge.
- Hy3 was fastest and the only model accurate on all three tested prompts; Solar Pro 4 was fine for generic text but weaker on reasoning and domain knowledge.
- Two scripting gotchas that caused empty runs: Cloudflare 1010 without a browser user agent, and Hy3 returning content null when include_reasoning was combined with any reasoning_effort; both are recorded as SKILL.md Pitfalls 1 and 2.

## Concepts
- Nous Inference API
- free model catalog
- LLM benchmark
- skill documentation
- Cloudflare 1010
- reasoning_effort

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api/references/nous-free-models.md`

_Importance: 5 · Confidence: 1_
