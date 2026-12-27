---
type: CommandRun
title: Verify turboquant8 API config across Hermes profiles
description: Checked develop, ollama, and default profiles using project venv Python
resource: agentmemory://observation/obs_mt9vknoi_95e1a5396a8e
tags: ["Hermes profile configuration", "turboquant8 provider", "YAML config validation", "commandrun"]
timestamp: 2026-08-26T09:12:05.343016+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A terminal command verified that the turboquant8 provider is configured identically across the develop, ollama, and default Hermes profiles, all pointing to http://127.0.0.1:8000/v1. The develop profile additionally confirms that quick_commands contains the tq08 key. This validates provider configuration consistency across profiles.

## Facts
- VENV interpreter: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- develop profile: tq08 in quick_commands = True; turboquant8 api = http://127.0.0.1:8000/v1
- ollama profile: turboquant8 api = http://127.0.0.1:8000/v1
- default profile: turboquant8 api = http://127.0.0.1:8000/v1
- Exit code 0; all config reads succeeded without error

## Concepts
- Hermes profile configuration
- turboquant8 provider
- YAML config validation

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
