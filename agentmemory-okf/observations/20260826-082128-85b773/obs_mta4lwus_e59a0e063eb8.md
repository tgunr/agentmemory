---
type: discovery
title: Inspect Hermes configuration
description: Locating and reading hermes config.yaml
resource: agentmemory://observation/obs_mta4lwus_e59a0e063eb8
tags: ["hermes config", "gateway API", "agent constraints", "MCP toolsets", "discovery"]
timestamp: 2026-08-26T13:25:00.432821+00:00
source: agentmemory
session_id: 20260826_082128_85b773
importance: 5
confidence: 1
---
# Summary

The user queried the Hermes configuration to understand the system's environment settings, gateway endpoints, and agent constraints. This provides crucial context for tool usage, timeouts, and available platforms/toolsets.

## Facts
- Config path: /Users/davec/.hermes/config.yaml
- Gateway API: https://api.kilo.ai/api/gateway
- Default model: kilo-auto/efficient
- Agent max_turns: 150
- Gateway timeout: 1800s
- Toolsets include hermes-cli and web
- MCP toolsets inheritance is enabled

## Concepts
- hermes config
- gateway API
- agent constraints
- MCP toolsets

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
