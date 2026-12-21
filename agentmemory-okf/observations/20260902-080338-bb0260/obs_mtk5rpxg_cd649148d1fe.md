---
type: file_edit
title: Rewrite MoA section in ~/.hermes/config.yaml
description: Python heredoc replaced the moa block to simplify presets and reference models
resource: agentmemory://observation/obs_mtk5rpxg_cd649148d1fe
tags: ["mixture of agents (MoA)", "model presets configuration", "config.yaml block replacement", "reference models and aggregator", "fanout user_turn", "degraded reference policy", "file_edit"]
timestamp: 2026-09-02T13:55:12.768213+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 6
confidence: 1
---
# Summary

A Python script performed an exact-string replacement of the entire `moa:` block in the Hermes config file, succeeding with exit code 0. The MoA (mixture-of-agents) setup was slimmed from 8 reference models with a separate `default` preset down to a single enabled `free-mix` preset of 3 free/cloud models, with aggregation moved to kilocode. The change consolidates fan-out configuration and drops local llama.cpp and xai/openrouter references.

## Facts
- Edited /Users/davec/.hermes/config.yaml via python3 heredoc; output: "updated /Users/davec/.hermes/config.yaml", exit code 0.
- Removed the "default" preset (openai-codex gpt-5.5 + openrouter deepseek/deepseek-v4-pro) and the top-level moa.reference_models / moa.aggregator / moa.enabled keys.
- moa.default_preset remains free-mix; presets now are free-mix (enabled: true) and all-free-cloud (enabled: false).
- free-mix reference_models reduced to 3: nous/tencent/hy3:free, nous/stepfun/step-3.7-flash:free, kilocode/kilo-auto/free.
- free-mix aggregator changed from nous/poolside/laguna-s-2.1:free to kilocode/stepfun/step-3.7-flash:free.
- Removed from free-mix references: nous/upstage/solar-pro4:free, nous/poolside/laguna-xs-2.1:free, nous/poolside/laguna-s-2.1:free, xai/grok-4.6, openrouter/nvidia/nemotron-3-super-120b-a12b:free, llamacpp/llama3.2:3b.
- Retained settings: degraded_reference_policy: loud, max_tokens: 4096, reference_max_tokens: 600, fanout: user_turn; all-free-cloud keeps tencent/hy3:free + kilocode/poolside/laguna-s-2.1:free with kilocode aggregator.

## Concepts
- mixture of agents (MoA)
- model presets configuration
- config.yaml block replacement
- reference models and aggregator
- fanout user_turn
- degraded reference policy

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
