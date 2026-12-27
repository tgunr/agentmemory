---
type: CommandRun
title: Inspect MOA config in ~/.hermes/config.yaml
description: Printed MOA, auxiliary, and model settings
resource: agentmemory://observation/obs_muo1y6hb_fbb12cc6f115
tags: ["MOA configuration", "YAML config", "reference models", "aggregator", "auxiliary compression", "commandrun"]
timestamp: 2026-09-30T11:59:02.732504+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The command read the Hermes configuration and summarized the active MOA preset, its reference models and aggregator, disabled and default presets, null auxiliary MOA overrides, compression settings, and default model. This establishes the current runtime model-routing configuration without exposing secrets.

## Facts
- MOA is enabled with default_preset free-mix and fanout user_turn
- free-mix aggregator is kilo-auto/free via kilocode
- free-mix references stepfun/step-3.7-flash:free (nous), meituan/longcat-2.0:free (nous), and kilo-auto/free (kilocode)
- free-mix has max_tokens 4096 and reference_max_tokens 600
- degraded_reference_policy is loud
- all-free-cloud preset is disabled; default preset references gpt-5.5 (openai-codex) and deepseek/deepseek-v4-pro (openrouter)
- auxiliary moa_reference and moa_aggregator are null
- compression uses apple-fm system at http://localhost:8001/v1 with context_length 128000 and timeout 120
- default model is kilo-auto/efficient via kilocode

## Concepts
- MOA configuration
- YAML config
- reference models
- aggregator
- auxiliary compression

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
