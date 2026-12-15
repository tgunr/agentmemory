---
type: CommandRun
title: Inspect Hermes configuration files
description: Checking model and provider settings in global and profile configs
resource: agentmemory://observation/obs_mxnqctak_5307f4fdcdc3
tags: ["YAML configuration", "model provider", "fallback providers", "hermes config", "commandrun"]
timestamp: 2026-12-14T20:33:37.100289+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 4
confidence: 1
---
# Summary

A python script was executed to parse and display YAML settings from the main Hermes configuration and the 'free' profile configuration. This was done to verify current model defaults and provider settings.

## Facts
- /Users/davec/.hermes/config.yaml uses model subquadratic/subq-savant-1.4 with provider custom:kilocode
- /Users/davec/.hermes/profiles/free/config.yaml uses model kilo-auto/free with provider custom:kilocode
- Both configs share fallback_providers: ['subq', 'ollama-launch', 'kilocode', 'anthropic', 'openai']

## Concepts
- YAML configuration
- model provider
- fallback providers
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 4 · Confidence: 1_
