---
type: CommandRun
title: Listed free models from NousResearch inference API catalog
description: Fetched 373 models, identified 7 free models with capabilities
resource: agentmemory://observation/obs_mt4h05rr_45bf4e7a372b
tags: ["LLM model catalog", "NousResearch inference API", "model pricing filter", "reasoning models", "multimodal models", "commandrun"]
timestamp: 2026-08-22T14:25:23.506822+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

The code queried the NousResearch inference API model catalog and filtered for zero-priced models. It found 373 total models, 7 of which are free, and printed their names, context lengths, input/output modalities, and capability flags (reasoning, tools, JSON output). This establishes the available free model inventory for downstream use.

## Facts
- API endpoint: https://inference-api.nousresearch.com/v1/models
- Total models in catalog: 373
- Free models (prompt price 0 and completion price 0): 7
- Free models: Meituan LongCat 2.0 (ctx 1048576, tools); Ox Alpha (ctx 1048576, reason/reason*M/tools/json, input text+image+video); Poolside Laguna S 2.1 (ctx 262144, tools); Poolside Laguna XS 2.1 (ctx 262144, tools); StepFun Step 3.7 Flash (ctx 262144, reason/reason*M/tools/json, input text+image+video); Tencent Hy3 (ctx 262144, reason/tools/json); Upstage Solar Pro 4 (ctx 524288, tools/json)
- Ox Alpha and StepFun Step 3.7 Flash have mandatory reasoning and support text/image/video input

## Concepts
- LLM model catalog
- NousResearch inference API
- model pricing filter
- reasoning models
- multimodal models

## Files
- `https://inference-api.nousresearch.com/v1/models`

_Importance: 4 · Confidence: 1_
