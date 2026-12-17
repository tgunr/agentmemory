---
type: CommandRun
title: Inspect Hermes configuration
description: Reading ~/.hermes/config.yaml via sed
resource: agentmemory://observation/obs_mxms2nyd_1c97844f61c9
tags: ["YAML configuration", "LLM providers", "context length", "API configuration", "commandrun"]
timestamp: 2026-12-14T04:33:56.677683+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

The user executed a sed command to extract a specific range of lines from the Hermes configuration file. This reveals the available AI providers, their API endpoints, and model-specific configurations like context lengths.

## Facts
- Configured providers include SubQ, Apple FM, Kilo Code, and llama.cpp
- SubQ uses API https://api.subq.ai/v1 with model subq-savant-latest
- Kilo Code provides multiple models (balanced, efficient, free, small) with varying context lengths
- llama.cpp is configured on localhost:8081 with 65536 context length
- Privacy setting redact_pii is set to false

## Concepts
- YAML configuration
- LLM providers
- context length
- API configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
