---
type: CommandRun
title: Inspect Hermes configuration
description: Checking vision and auxiliary settings in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mwvc3s9v_85dc1c0e1c62
tags: ["YAML configuration", "vision model configuration", "auxiliary services", "plugin toolsets", "commandrun"]
timestamp: 2026-11-24T23:37:08.323047+00:00
source: agentmemory
session_id: local-638319a7382e5e4a566f453e02bf79b3893216664ef98f81f6b393ea4238ea76
importance: 4
confidence: 1
---
# Summary

The user ran grep commands to inspect the vision and auxiliary service configurations within the Hermes config file. This reveals the specific models and timeouts being used for vision and approval tasks.

## Facts
- vision model is set to 'kilo-auto/efficient' via 'kilocode' provider
- vision download_timeout is 30 and general timeout is 120
- auxiliary approval settings use 'kilo-auto/efficient' with a 30s timeout
- configuration includes plugin toolsets like acp (homeassistant) and cli (a2a)

## Concepts
- YAML configuration
- vision model configuration
- auxiliary services
- plugin toolsets

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
