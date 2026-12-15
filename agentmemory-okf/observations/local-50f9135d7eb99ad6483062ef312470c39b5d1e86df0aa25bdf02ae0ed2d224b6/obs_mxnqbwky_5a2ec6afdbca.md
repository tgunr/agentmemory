---
type: CommandRun
title: Inspect Hermes configuration files
description: Checking provider settings in global and profile-specific YAML configs
resource: agentmemory://observation/obs_mxnqbwky_5a2ec6afdbca
tags: ["YAML configuration", "Hermes config", "provider configuration", "commandrun"]
timestamp: 2026-12-14T20:32:54.706420+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 4
confidence: 1
---
# Summary

The user executed a Python script to parse Hermes configuration files. The inspection revealed that no AI providers (Anthropic or OpenAI) are currently configured in either the main or the 'free' profile settings.

## Facts
- /Users/davec/.hermes/config.yaml: anthropic and openai providers are NOT CONFIGURED
- /Users/davec/.hermes/profiles/free/config.yaml: anthropic and openai providers are NOT CONFIGURED
- Both YAML files are syntactically valid

## Concepts
- YAML configuration
- Hermes config
- provider configuration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 4 · Confidence: 1_
