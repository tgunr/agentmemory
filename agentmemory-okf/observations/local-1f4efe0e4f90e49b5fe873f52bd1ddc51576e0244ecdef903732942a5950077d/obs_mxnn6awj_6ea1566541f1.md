---
type: CommandRun
title: Inspect Hermes configuration
description: Searching for provider and model definitions in config.yaml
resource: agentmemory://observation/obs_mxnn6awj_6ea1566541f1
tags: ["model provider configuration", "API gateway", "context length", "YAML configuration", "commandrun"]
timestamp: 2026-12-14T19:04:34.483403+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The user executed a grep command on ~/.hermes/config.yaml to identify model providers and catalog settings. This reveals the current active model and the configuration structure for various API providers like Kilocode and SubQ.

## Facts
- Default model is subquadratic/subq-savant-1.4 using custom:kilocode provider
- Kilocode base URL is https://api.kilo.ai/api/gateway
- SubQ provider configuration found with API base https://api.subq.ai/v1
- SubQ models include subq-savant-latest (4M context) and subq-snap-1.2 (128k context)

## Concepts
- model provider configuration
- API gateway
- context length
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
