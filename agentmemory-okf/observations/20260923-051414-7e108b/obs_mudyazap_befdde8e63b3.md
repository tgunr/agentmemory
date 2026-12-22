---
type: CommandRun
title: Inspected auto-router model pricing and context lengths
description: Python script queried /tmp/kilo_models.json for Kilo AI and OpenRouter auto models
resource: agentmemory://observation/obs_mudyazap_befdde8e63b3
tags: ["auto-routing models", "LLM model pricing", "context length", "Kilo AI", "OpenRouter", "commandrun"]
timestamp: 2026-09-23T10:19:19.725328+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 3
confidence: 1
---
# Summary

A Python one-liner loaded /tmp/kilo_models.json and printed description, context length, and prompt/completion pricing for seven auto-routing model IDs. Frontier, Balanced, and Efficient all offer 1M context with unset pricing (-1), while Small has 262k context with micro-pricing and Free is costless but may log prompts. This information supports model selection decisions based on cost, context window, and data sensitivity.

## Facts
- kil o-auto/frontier (Auto Frontier): ctx 1000000, prompt -1, completion -1
- kilo-auto/balanced (Auto Balanced): ctx 1000000, prompt -1, completion -1
- kilo-auto/efficient (Auto Efficient): ctx 1000000, prompt -1, completion -1
- kilo-auto/free (Auto Free): ctx 256000, prompt 0, completion 0; no credits required but warns prompts may be logged and is not suitable for production/sensitive data
- kilo-auto/small (Auto Small): ctx 262144, prompt 0.00000005, completion 0.0000004
- openrouter/auto and openrouter/auto-beta: ctx None, prompt -1, completion -1
- Exit code 0, no errors

## Concepts
- auto-routing models
- LLM model pricing
- context length
- Kilo AI
- OpenRouter

## Files
- `/tmp/kilo_models.json`

_Importance: 3 · Confidence: 1_
