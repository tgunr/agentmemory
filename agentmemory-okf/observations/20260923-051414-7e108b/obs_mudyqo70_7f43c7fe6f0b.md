---
type: CommandRun
title: Inspected OpenRouter models and provider prefixes in /tmp/kilo_models.json
description: Python one-liner queried local model catalog JSON for openrouter/ entries and pricing
resource: agentmemory://observation/obs_mudyqo70_7f43c7fe6f0b
tags: ["model catalog JSON", "OpenRouter model routing", "provider prefix grouping", "model pricing fields", "commandrun"]
timestamp: 2026-09-23T10:31:31.832609+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 3
confidence: 1
---
# Summary

The agent inspected the local model catalog at /tmp/kilo_models.json to check how OpenRouter models are represented and to see the provider distribution. It found only 6 openrouter/ entries, mostly routers with placeholder pricing of -1 (only openrouter/free has 0), and confirmed openai and qwen dominate the provider prefixes. This clarifies whether OpenRouter is treated as a provider prefix or accessed per-upstream-provider in this catalog.

## Facts
- Only 6 models have IDs prefixed with openrouter/ in /tmp/kilo_models.json
- openrouter/ models: auto-beta (-1 prompt/-1 completion), fusion (-1/-1), pareto-code (-1/-1), free (0/0, "OpenRouter Free Models Router"), bodybuilder (-1/-1), auto (-1/-1)
- Pricing value of -1 appears to denote non-standard/variable pricing; openrouter/free lists 0/0
- Top provider prefixes by model count: openai 63, qwen 53, google 28, mistralai 18, z-ai 16, anthropic 15, deepseek 15, nvidia 10, minimax 8, meta-llama 8, moonshotai 7, x-ai 7, tencent 7, inclusionai 6, cohere 6
- Command exited with code 0 and no error

## Concepts
- model catalog JSON
- OpenRouter model routing
- provider prefix grouping
- model pricing fields

## Files
- `/tmp/kilo_models.json`

_Importance: 3 · Confidence: 1_
