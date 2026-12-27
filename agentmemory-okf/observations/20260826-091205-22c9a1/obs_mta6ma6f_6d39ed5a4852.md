---
type: CommandRun
title: Inspect Hermes default profile model config and gateway launch agent
description: Determine active provider/model and running gateway profile
resource: agentmemory://observation/obs_mta6ma6f_6d39ed5a4852
tags: ["Hermes gateway", "model provider", "LaunchAgent", "profile config", "commandrun"]
timestamp: 2026-08-26T14:21:16.932749+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes default profile configuration and gateway launch agent to identify the active model provider and running gateway context. The default profile uses the agentmemory provider with two configured default models, while the gateway runs under the base HERMES_HOME. The process inspection for PID 81635 produced no matching output.

## Facts
- Config path inspected: ~/.hermes/profiles/default/config.yaml
- Line 83 sets provider: agentmemory
- Line 104 default_model: llama3.2:3b
- Line 113 default_model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Line 125 sets agent: {}
- Line 162 has commented-out provider: openrouter
- Gateway plist ~/Library/LaunchAgents/ai.hermes.gateway.plist sets HERMES_HOME=/Users/davec/.hermes
- Gateway plist launches python hermes_cli.main with stderr logging to ~/.hermes/logs/gateway.error.log
- Process 81635 args lookup returned no profile/model matches (process may not be running or args filtered out)

## Concepts
- Hermes gateway
- model provider
- LaunchAgent
- profile config

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 4 · Confidence: 1_
