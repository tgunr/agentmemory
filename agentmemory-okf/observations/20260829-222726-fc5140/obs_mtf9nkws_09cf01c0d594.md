---
type: FileRead
title: Read optimize.py script
description: Examining the unified model routing and MCP classification script
resource: agentmemory://observation/obs_mtf9nkws_09cf01c0d594
tags: ["model routing", "MCP server classification", "model guard", "command emission", "configuration validation", "fileread"]
timestamp: 2026-08-30T03:45:07.224615+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The user is inspecting `optimize.py`, a script designed to provide a single unified optimization command for both model selection and MCP server configuration. It includes specific logic to validate providers against the local configuration to avoid invalid `/model` commands.

## Facts
- The script `optimize.py` combines `model-selection-routing` and `classify` skills.
- It performs two main actions: MCP server toggling via `apply_classify.py` and model switching via `/model` command emission.
- Includes a "model guard" that checks `config.yaml`'s `providers` block to prevent emitting commands for unconfigured providers.
- The script uses `subprocess` to run `classify.py` and `router.py`.

## Concepts
- model routing
- MCP server classification
- model guard
- command emission
- configuration validation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
