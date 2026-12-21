---
type: CommandRun
title: Verified MCP server state across default profile and root config
description: Ran hermes profile list and inspected both config.yaml files for enabled MCP servers
resource: agentmemory://observation/obs_mtf9tg5g_ab34543ed756
tags: ["hermes profile management", "MCP server configuration", "YAML config inspection", "commandrun"]
timestamp: 2026-08-30T03:49:40.989822+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

The command confirmed that the active hermes profile is "default" and that both the default profile config and the root config have the same set of enabled MCP servers: agentmemory and context7. This verifies the current state before any changes are made by apply_classify.py, which edits the root config.

## Facts
- Active hermes profile is "default"
- Enabled MCP servers in default profile (/Users/davec/.hermes/profiles/default/config.yaml): agentmemory, context7
- Enabled MCP servers in root config (/Users/davec/.hermes/config.yaml): agentmemory, context7
- Both configs are in sync; apply_classify.py currently edits the root config

## Concepts
- hermes profile management
- MCP server configuration
- YAML config inspection

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
