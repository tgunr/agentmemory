---
type: CommandRun
title: Configure Hermes fallback providers and disable paid plugins
description: Python script execution via terminal to modify YAML configurations
resource: agentmemory://observation/obs_mxnqgeiw_32ee149e944d
tags: ["YAML configuration", "plugin management", "fallback providers", "hermes config", "commandrun"]
timestamp: 2026-12-14T20:36:24.584783+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 7
confidence: 1
---
# Summary

The user executed a Python script to update Hermes configuration files. This update prioritizes local/alternative providers (Ollama, Kilocode, Subq) and removes access to Anthropic and OpenAI providers to ensure a free/local-first setup.

## Facts
- Modified /Users/davec/.hermes/config.yaml
- Modified /Users/davec/.hermes/profiles/free/config.yaml
- Set fallback_providers to ['ollama-launch', 'kilocode', 'subq']
- Disabled 'anthropic-provider' and 'openai-provider' plugins
- Removed 'anthropic' and 'openai' provider configurations from the files

## Concepts
- YAML configuration
- plugin management
- fallback providers
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 7 · Confidence: 1_
