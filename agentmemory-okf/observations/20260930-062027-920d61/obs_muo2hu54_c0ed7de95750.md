---
type: CommandRun
title: Hermes MOA presets config inspection
description: Ran `hermes config get moa.presets.free-mix` and `hermes config get moa.presets`
resource: agentmemory://observation/obs_muo2hu54_c0ed7de95750
tags: ["Hermes MOA presets", "moa.presets.free-mix", "aggregator and reference models", "未识别的配置键", "commandrun"]
timestamp: 2026-09-30T12:14:19.861116+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

Inspected Hermes MOA (Mixture of Agents) configuration to understand preset definitions. The `free-mix` preset exists in the config file but is not a recognized Hermes config key, though its values were printed anyway. It defines three free reference models with kilo-auto/free as aggregator, while the default preset uses OpenAI Codex and OpenRouter DeepSeek with OpenRouter as aggregator.

## Facts
- Config key `moa.presets.free-mix` is NOT recognized by Hermes; values came from config file directly
- free-mix preset: 3 reference models (nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, kilocode/kilo-auto/free), aggregator kilocode/kilo-auto/free
- free-mix settings: degraded_reference_policy=loud, max_tokens=4096, reference_max_tokens=600, fanout=user_turn
- default preset: reference models openai-codex/gpt-5.5 and openrouter/deepseek/deepseek-v4-pro; aggregator openrouter

## Concepts
- Hermes MOA presets
- moa.presets.free-mix
- aggregator and reference models
- 未识别的配置键

## Files
- `hermes config`

_Importance: 4 · Confidence: 1_
