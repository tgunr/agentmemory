---
type: CommandRun
title: Inspect Jev Router and kilo-auto model pricing catalog
description: Script read /tmp/kilo_models.json and printed router descriptions plus kilo-auto and router-type model pricing
resource: agentmemory://observation/obs_mul7z37s_44a0fc966ffa
tags: ["model routing", "router model selection", "pricing tiers", "kilo-auto", "OpenRouter auto router", "Jev router", "commandrun"]
timestamp: 2026-09-28T12:24:24.325366+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 3
confidence: 1
---
# Summary

A script queried the local model catalog JSON to examine the Jev Router description and enumerate auto-router tiers and router models along with their pricing. This helps determine routing and cost behavior when selecting models for agent requests.

## Facts
- typesafe/jev-router description: Jev Router picks the best model and reasoning effort for each request, balancing quality, speed, and cost; it runs on Jev (TypeSafe's first System One model) and adapts over time.
- kilo-auto/efficient (Auto Efficient) pricing: prompt -1, completion -1, request 0, image 0, web_search 0, internal_reasoning 0.
- kilo-auto/free (Auto Free) pricing: prompt 0, completion 0, input_cache_read 0, input_cache_write 0, request 0, image 0, web_search 0, internal_reasoning 0.
- Router-type models found: typesafe/jev-router (prompt -1, completion -1), openrouter/auto-beta (OpenRouter Auto Router Beta, prompt -1, completion -1), and openrouter/fusion (OpenRouter Fusion, prompt -1, completion -1).
- Catalog also lists many provider models with per-token pricing including cache read/write, web_search, and internal_reasoning fees (DeepSeek, OpenAI GPT Astra/Sol/Terra/Luna, Z.ai GLM, xAI Grok, Anthropic Claude Fable/Haiku/Sonnet, Google Gemini Pro/Flash, Moonshot Kimi).

## Concepts
- model routing
- router model selection
- pricing tiers
- kilo-auto
- OpenRouter auto router
- Jev router

## Files
- `/tmp/kilo_models.json`

_Importance: 3 · Confidence: 1_
