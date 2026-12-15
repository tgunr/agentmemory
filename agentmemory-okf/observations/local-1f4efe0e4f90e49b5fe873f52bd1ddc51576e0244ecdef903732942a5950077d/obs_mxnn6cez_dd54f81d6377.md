---
type: CommandRun
title: Inspect Kilocode configuration in config.yaml
description: Searching ~/.hermes/config.yaml for Kilocode API settings
resource: agentmemory://observation/obs_mxnn6cez_dd54f81d6377
tags: ["YAML configuration", "API gateway", "context length", "environment variables", "commandrun"]
timestamp: 2026-12-14T19:04:36.443035+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user ran a shell command to grep the Kilocode section within the ~/.hermes/config.yaml file. This revealed the API gateway URL, model configurations, and context window specifications.

## Facts
- Kilocode API endpoint is https://api.kilo.ai/api/gateway
- API key is retrieved via environment variable ${KILOCODE_API_KEY}
- Default model is kilo-auto/efficient
- Available models include kilo-auto/balanced, kilo-auto/efficient, kilo-auto/free, and kilo-auto/small
- Context lengths range from 256,000 to 1,000,000 tokens

## Concepts
- YAML configuration
- API gateway
- context length
- environment variables

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
