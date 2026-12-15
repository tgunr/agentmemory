---
type: CommandRun
title: Inspect Hermes worker configuration
description: Checking plugin status and MCP server definitions in config.yaml
resource: agentmemory://observation/obs_muuruyr3_b761ea623c5d
tags: ["MCP servers", "YAML configuration", "worker profile", "plugin management", "commandrun"]
timestamp: 2026-10-05T04:50:59.820572+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

The user executed shell commands to grep for enabled/disabled flags and preview the first 25 lines of the worker configuration. This reveals the active MCP server landscape and their respective commands/arguments.

## Facts
- The worker configuration is located at ~/.hermes/profiles/worker/config.yaml
- Multiple MCP servers are configured, including agentmemory, desktop-commander, git, and basic-memory
- Most plugins/servers are currently enabled: true, except for those near lines 134-147
- agentmemory uses a standalone mjs file at /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs

## Concepts
- MCP servers
- YAML configuration
- worker profile
- plugin management

## Files
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 4 · Confidence: 1_
