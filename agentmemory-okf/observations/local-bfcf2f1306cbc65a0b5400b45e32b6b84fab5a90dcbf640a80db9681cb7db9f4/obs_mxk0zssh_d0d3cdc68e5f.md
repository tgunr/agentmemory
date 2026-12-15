---
type: discovery
title: Inspect Hermes configuration and model providers
description: Examining ~/.hermes/config.yaml for model settings
resource: agentmemory://observation/obs_mxk0zssh_d0d3cdc68e5f
tags: ["LLM provider configuration", "YAML configuration", "API endpoints", "context length", "discovery"]
timestamp: 2026-12-12T06:20:20.993840+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

The user executed a shell command and a Python script to parse the Hermes configuration file. This revealed the active model provider, API endpoints for multiple local and remote providers, and specific model configurations.

## Facts
- Default model is 'subq-savant-latest' via 'subq' provider.
- SubQ API base URL: https://api.subq.ai/v1
- Available providers include subq, apple-fm (localhost:8001), kilocode, llamacpp (127.0.0.1:8081), ollama-launch (192.168.88.7:11434), and turboquant (127.0.0.1:8000).
- SubQ context length for 'subq-savant-latest' is 4,000,000 tokens.

## Concepts
- LLM provider configuration
- YAML configuration
- API endpoints
- context length

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
