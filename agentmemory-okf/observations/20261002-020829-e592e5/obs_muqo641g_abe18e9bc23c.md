---
type: CommandRun
title: Verified KILOCODE_API_KEY env presence and kilocode provider config
description: Ran grep checks on ~/.hermes/.env, config.yaml, and profiles/cc/config.yaml
resource: agentmemory://observation/obs_muqo641g_abe18e9bc23c
tags: ["environment variable injection", "LLM gateway configuration", "YAML provider config", "kilocode", "commandrun"]
timestamp: 2026-10-02T07:56:36.722727+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A terminal command checked whether the KILOCODE_API_KEY environment variable is available to the gateway and inspected kilocode provider blocks in the root and cc-profile configs. The key exists in .env, and config.yaml defines a kilocode provider pointing at https://api.kilo.ai/api/gateway with the key injected from env, default model kilo-auto/efficient, model discovery disabled, and two models each with 1M context length. The cc profile template contains no kilocode block.

## Facts
- KILOCODE_API_KEY is present in ~/.hermes/.env (grep count = 1)
- Root config.yaml kilocode block starts at line 744 with api: https://api.kilo.ai/api/gateway
- api_key uses ${KILOCODE_API_KEY}; default_model is kilo-auto/efficient; discover_models is false
- Models kilo-auto/balanced and kilo-auto/efficient both have context_length: 1000000
- profiles/cc/config.yaml has no kilocode block (empty output)

## Concepts
- environment variable injection
- LLM gateway configuration
- YAML provider config
- kilocode

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
