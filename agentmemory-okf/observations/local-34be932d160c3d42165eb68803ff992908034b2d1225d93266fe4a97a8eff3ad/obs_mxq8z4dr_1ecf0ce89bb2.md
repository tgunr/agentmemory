---
type: FileRead
title: Read Hermes Configuration
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mxq8z4dr_1ecf0ce89bb2
tags: ["agent configuration", "YAML config", "model orchestration", "fileread"]
timestamp: 2026-12-16T14:50:23.343145+00:00
source: agentmemory
session_id: local-34be932d160c3d42165eb68803ff992908034b2d1225d93266fe4a97a8eff3ad
importance: 5
confidence: 1
---
# Summary

The agent read the global Hermes configuration file to understand environment settings, model providers, and agent behaviors. This provides context on the underlying orchestration and toolset constraints.

## Facts
- Config version is 59
- Agent settings include max_turns: '100' and reasoning_effort: high
- Uses subquadratic/subq-savant-1.4 for various auxiliary tasks (compression, curator, mcp, etc.) via kilocode provider
- Contains personality definitions: hype, kawaii, and surfer
- Bedrock discovery is enabled

## Concepts
- agent configuration
- YAML config
- model orchestration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
