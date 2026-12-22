---
type: FileRead
title: Fallback Providers documentation read
description: Read first 120 lines of fallback-providers.md via terminal
resource: agentmemory://observation/obs_mxudijnb_dfbd16df01f9
tags: ["Fallback Providers", "LLM provider failover", "config.yaml", "fileread"]
timestamp: 2026-12-19T12:08:32.759245+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

Read the Fallback Providers documentation for Hermes Agent, which describes automatic failover to backup LLM providers. The document covers credential pools, primary model fallback with provider:model chains, and auxiliary task fallback, along with YAML configuration under fallback_providers and the min_switch_reset_seconds setting.

## Facts
- File path: apps/docs/content/en/user-guide/features/fallback-providers.md
- Three resilience layers: credential pools, primary model fallback, auxiliary task fallback
- Configuration via `hermes fallback` CLI or YAML `fallback_providers:` list in ~/.hermes/config.yaml
- Each fallback entry requires `provider` and `model` fields; missing fields are ignored with warnings
- `fallback.min_switch_reset_seconds` config key defaults to 0, controls when to skip fallback switch
- Legacy `fallback_model` singular key is still honored for backward compatibility
- Gemini fallback accepts provider names: gemini, google, google-gemini, google-ai-studio

## Concepts
- Fallback Providers
- LLM provider failover
- config.yaml

## Files
- `apps/docs/content/en/user-guide/features/fallback-providers.md`

_Importance: 3 · Confidence: 1_
