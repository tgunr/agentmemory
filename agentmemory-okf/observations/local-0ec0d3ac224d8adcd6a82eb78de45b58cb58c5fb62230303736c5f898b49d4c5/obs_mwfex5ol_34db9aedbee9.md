---
type: CommandRun
title: Inspect Hermes configuration
description: Extracting model and reasoning settings from config.yaml
resource: agentmemory://observation/obs_mwfex5ol_34db9aedbee9
tags: ["LLM configuration", "reasoning effort", "API gateway", "commandrun"]
timestamp: 2026-11-13T20:11:39.136033+00:00
source: agentmemory
session_id: local-0ec0d3ac224d8adcd6a82eb78de45b58cb58c5fb62230303736c5f898b49d4c5
importance: 5
confidence: 1
---
# Summary

The user executed a python script to parse the ~/.hermes/config.yaml file. This revealed the core LLM configuration, including the provider, endpoint, and high reasoning effort setting used by the agent.

## Facts
- Model provider is 'kilocode'
- Base URL: https://api.kilo.ai/api/gateway
- Default model: kilo-auto/efficient
- Reasoning effort is set to 'high'
- No reasoning overrides or text verbosity overrides are configured

## Concepts
- LLM configuration
- reasoning effort
- API gateway

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
