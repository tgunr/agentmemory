---
type: FileRead
title: Hermes config.yaml read via terminal
description: cat ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4dp1ai_0e7879174edd
tags: ["LLM provider configuration", "YAML config", "AI coding agent settings", "fileread"]
timestamp: 2026-08-22T12:52:45.641314+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

The agent read ~/.hermes/config.yaml to inspect the Hermes AI coding agent configuration. The file defines the default model, multiple local and remote LLM providers with their model lists and context lengths, fallback providers, enabled toolsets, and agent runtime parameters such as max_turns and gateway timeouts.

## Facts
- Default model: upstage/solar-pro4:free via nous provider at https://inference-api.nousresearch.com/v1
- ollama_num_ctx is 65536
- Configured providers: ollama-launch, apple-fm, llamacpp, kilocode, turboquant
- Fallback providers include kilocode and several openrouter free models
- Toolsets: hermes-cli, web
- Agent settings: max_turns 150, gateway_timeout 1800, api_max_retries 3
- Output was truncated at "image_inpu"

## Concepts
- LLM provider configuration
- YAML config
- AI coding agent settings

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
