---
type: CommandRun
title: Verify MCP servers and Hermes configuration
description: Checking status of agentmemory and basic-memory MCP servers
resource: agentmemory://observation/obs_mt4epnt5_59bf385e4856
tags: ["MCP servers", "Hermes configuration", "agentmemory", "memory provider", "commandrun"]
timestamp: 2026-08-22T13:21:14.438466+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The command verified that both required MCP servers are active and that the Hermes configuration is correctly pointing to 'agentmemory' as the provider. This ensures the memory infrastructure is properly initialized.

## Facts
- Both 'agentmemory' and 'basic-memory' MCP servers are enabled and live
- agentmemory path: /Users/davec/MCP_Local/ag...
- basic-memory path: /Users/davec/.local/bin/b...
- Hermes config (~/.hermes/config.yaml) confirms 'agentmemory' as the memory provider

## Concepts
- MCP servers
- Hermes configuration
- agentmemory
- memory provider

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
