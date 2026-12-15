---
type: CommandRun
title: Inspect Hermes Kilo Code configuration
description: Querying provider settings for Kilo Code via hermes CLI
resource: agentmemory://observation/obs_mtlp2ums_b4bcb93a8b6f
tags: ["LLM provider configuration", "context window", "API gateway", "hermes config", "commandrun"]
timestamp: 2026-09-03T15:43:30.958395+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

The command searched the Hermes config for 'kilo' related strings and retrieved the JSON configuration for the kilocode provider. This reveals the API gateway, model selection, and context window limits for the Kilo Code integration.

## Facts
- Hermes configuration contains a provider named 'kilocode'
- Kilo Code API endpoint is https://api.kilo.ai/api/gateway
- Default model is set to kilo-auto/efficient
- Available models include kilo-auto/free, kilo-auto/efficient, and kilo-auto/balanced
- All available models support a context length of 65536

## Concepts
- LLM provider configuration
- context window
- API gateway
- hermes config

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
