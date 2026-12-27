---
type: discovery
title: Kilo/OpenRouter probe of deepseek-v4.1-flash-1214 model behavior
description: Ran kilo_probe2.py against a model via OpenRouter/Kilo gateway
resource: agentmemory://observation/obs_mxw0tjp6_7f7dc9ffab90
tags: ["OpenRouter", "Kilo gateway", "reasoning_effort", "DeepSeek model probing", "model behavior quirk", "discovery"]
timestamp: 2026-12-20T15:48:43.386278+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A probe script tested deepseek/deepseek-v4.1-flash-1214 through the Kilo/OpenRouter gateway across three scenarios. Plain and tool-augmented calls succeeded with content, but setting reasoning_effort to none resulted in empty content and a length-truncated finish, indicating that parameter disables user-visible output. This is a behavioral quirk worth accounting for in routing/config.

## Facts
- Model served: deepseek/deepseek-v4.1-flash-1214
- Supported parameters: max_tokens, temperature, tools, reasoning, include_reasoning
- Architecture: input modalities text+image, output text, context_length 1,000,000, max_completion_tokens 65536, not moderated
- Plain request: 200 OK, content 'ready', reasoning 46 chars, usage 38+13=51 tokens, cost 2.3e-05
- With tools request: 200 OK, content 'click 120 340', reasoning 127 chars, usage 323+39=362 tokens, cost 0.00012
- reasoning_effort=none request: 200 OK but content empty, finish_reason 'length', reasoning 68 chars, 20 reasoning tokens consumed, output truncated
- Setting reasoning_effort to none causes the model to spend all completion tokens on reasoning and produce no visible content

## Concepts
- OpenRouter
- Kilo gateway
- reasoning_effort
- DeepSeek model probing
- model behavior quirk

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/kilo_probe2.py`

_Importance: 5 · Confidence: 1_
