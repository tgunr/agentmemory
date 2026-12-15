---
type: CommandRun
title: Configure Hermes fallback providers and plugins
description: Updating YAML configurations for provider fallback chains
resource: agentmemory://observation/obs_mxnskjmq_d0d9646de0c8
tags: ["fallback providers", "plugin management", "YAML configuration", "LLM provider orchestration", "commandrun"]
timestamp: 2026-12-14T21:35:37.058648+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 7
confidence: 1
---
# Summary

Executed a Python script via terminal to modify Hermes configuration files. The script establishes a prioritized fallback mechanism for LLM providers and ensures the OpenRouter plugin is active.

## Facts
- Updated /Users/davec/.hermes/config.yaml and /Users/davec/.hermes/profiles/free/config.yaml
- Set fallback_providers chain: kilocode -> openrouter -> subq -> kilo-efficient
- Enabled 'openrouter-provider' plugin in both configurations
- Configured OpenRouter default model to 'nousresearch/hermes-3-llama-3.1-405b:free'
- Updated kilocode default model to 'kilo-auto/free'
- Configured Kilo Efficient provider with 'kilo-auto/efficient' model

## Concepts
- fallback providers
- plugin management
- YAML configuration
- LLM provider orchestration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 7 · Confidence: 1_
