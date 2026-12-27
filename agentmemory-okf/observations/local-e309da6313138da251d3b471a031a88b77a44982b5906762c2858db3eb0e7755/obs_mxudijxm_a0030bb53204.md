---
type: CommandRun
title: Inspect Hermes config.yaml model and fallback settings
description: Checked current model provider and fallback configuration
resource: agentmemory://observation/obs_mxudijxm_a0030bb53204
tags: ["Hermes agent configuration", "model provider setup", "fallback providers", "commandrun"]
timestamp: 2026-12-19T12:08:33.130054+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

Inspected ~/.hermes/config.yaml to review the active model configuration and fallback-related settings. The primary model is subq-savant-1.4 via the kilocode provider, with fallback_providers defined elsewhere in the file.

## Facts
- Model default: subquadratic/subq-savant-1.4
- Model provider: kilocode
- Model base_url: https://api.kilo.ai/api/gateway
- Model api_mode: chat_completions
- model_catalog enabled: false
- fallback_providers defined at line 297 of config.yaml
- paste_collapse_threshold_fallback: 5

## Concepts
- Hermes agent configuration
- model provider setup
- fallback providers

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
