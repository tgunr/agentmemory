---
type: CommandRun
title: Diagnosed Hermes gateway errors and resolved model config
description: Ran log tail, config get model, and LaunchAgents profile precedence check
resource: agentmemory://observation/obs_mta7c9la_1d1dcd86fd6d
tags: ["gateway error logging", "MCP client stdio JSONRPC", "Hermes config resolution", "turboquant provider", "LaunchAgents plist", "bluebubbles platform", "commandrun"]
timestamp: 2026-08-26T14:41:29.227195+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Investigated Hermes gateway initialization issues by inspecting recent error logs, reading the resolved model config via hermes config get model, and checking profile precedence in the LaunchAgents plist. The logs reveal MCP JSONRPC parse failures and an unreachable bluebubbles server at localhost:1234, while the resolved config points to the turboquant provider at a local base URL with model nous/hy3-free. No profile was found in the LaunchAgents plist, leaving the default profile in effect.

## Facts
- Gateway error log at /Users/davec/.hermes/logs/gateway.error.log shows repeated MCP client stdio JSONRPC parsing ValidationErrors and a bluebubbles connection failure to http://localhost:1234
- hermes config get model resolves to default model nous/hy3-free, ollama_num_ctx 65536, provider turboquant, base_url http://127.0.0.1:8000/v1
- grep for profile in ~/Library/LaunchAgents/ai.hermes.gateway.plist returned no matches
- Command exit code was 0

## Concepts
- gateway error logging
- MCP client stdio JSONRPC
- Hermes config resolution
- turboquant provider
- LaunchAgents plist
- bluebubbles platform

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
