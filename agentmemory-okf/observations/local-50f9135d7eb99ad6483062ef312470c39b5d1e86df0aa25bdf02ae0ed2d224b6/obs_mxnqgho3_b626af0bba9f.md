---
type: CommandRun
title: Inspect Hermes Configuration Files
description: Verifying model defaults and provider settings in YAML configs
resource: agentmemory://observation/obs_mxnqgho3_b626af0bba9f
tags: ["YAML configuration", "Model fallback providers", "Hermes profiles", "commandrun"]
timestamp: 2026-12-14T20:36:28.659820+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

Ran a Python script to parse and display specific keys from the global and free profile Hermes configuration files. This was done to understand the model fallback chain and provider-specific defaults.

## Facts
- /Users/davec/.hermes/config.yaml default model is subquadratic/subq-savant-1.4
- /Users/davec/.hermes/profiles/free/config.yaml default model is kilo-auto/free
- Fallback providers for both configs are: ['ollama-launch', 'kilocode', 'subq']
- Subq provider uses subq-savant-latest
- Kilocode provider uses kilo-auto/efficient

## Concepts
- YAML configuration
- Model fallback providers
- Hermes profiles

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 5 · Confidence: 1_
