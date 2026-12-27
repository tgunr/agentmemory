---
type: discovery
title: ruamel.yaml availability across Python environments
description: Checked three interpreters for ruamel.yaml module
resource: agentmemory://observation/obs_mta73f07_8ac196c5f0cf
tags: ["ruamel.yaml", "Python environment dependencies", "venv", "discovery"]
timestamp: 2026-08-26T14:34:36.340672+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

A probe checked three Python interpreters for the ruamel.yaml module. Only the hermes-agent venv has it installed; both the turboquant-mlx venv and system python3 lack it. Use the hermes venv interpreter when ruamel.yaml is required.

## Facts
- /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python: ModuleNotFoundError (no ruamel)
- /Users/davec/.hermes/hermes-agent/.venv/bin/python: has ruamel.yaml installed
- system python3: ModuleNotFoundError (no ruamel)

## Concepts
- ruamel.yaml
- Python environment dependencies
- venv

_Importance: 3 · Confidence: 1_
