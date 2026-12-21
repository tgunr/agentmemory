---
type: CommandRun
title: Query models_dev_cache.json for subq Savant model cost and limits
description: Python one-liner inspecting cached model metadata for subscription providers
resource: agentmemory://observation/obs_mxms40p2_efb8d9857fd1
tags: ["models_dev_cache.json", "model pricing metadata", "context window limits", "subq provider", "commandrun"]
timestamp: 2026-12-14T04:34:59.846141+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 3
confidence: 1
---
# Summary

Ran a terminal Python script to look up pricing and context limits for models from the "subq" provider in the local models_dev_cache.json. It identified a single matching model, subq-savant-1.4, with input cost 0.1, output cost 0.5, cache_read 0.01, and a 4,194,304-token context/output limit. This confirms the provider/model metadata used by the agent's model configuration.

## Facts
- Loaded JSON from /Users/davec/.hermes/models_dev_cache.json
- Filtered providers whose id contains "subq" (case-insensitive) or whose name contains "subquadratic"
- Found provider id "subq" with model id "subq-savant-1.4"
- subq-savant-1.4 cost: input 0.1, output 0.5, cache_read 0.01
- subq-savant-1.4 limit: context 4194304, output 4194304
- Command exit_code 0, no error, duration 134ms

## Concepts
- models_dev_cache.json
- model pricing metadata
- context window limits
- subq provider

## Files
- `/Users/davec/.hermes/models_dev_cache.json`

_Importance: 3 · Confidence: 1_
