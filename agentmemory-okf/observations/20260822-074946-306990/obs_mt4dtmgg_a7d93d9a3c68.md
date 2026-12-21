---
type: CommandRun
title: Verified basic-memory MCP server configuration status
description: Checked processes and ~/.hermes/config.yaml for basic-memory and qdrant-memory
resource: agentmemory://observation/obs_mt4dtmgg_a7d93d9a3c68
tags: ["MCP server configuration", "basic-memory", "hermes config.yaml", "commandrun"]
timestamp: 2026-08-22T12:56:19.694472+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The user ran diagnostics to determine whether the basic-memory MCP server is active. The configuration file shows basic-memory is set up but no process is currently running, and no qdrant-memory configuration exists in the Hermes config directory.

## Facts
- basic-memory is configured in ~/.hermes/config.yaml with command /Users/davec/.local/bin/basic-memory and args: mcp
- No basic-memory process is currently running (ps aux returned empty)
- context7 MCP server is also configured (command: npx)
- No qdrant-memory configuration found anywhere in ~/.hermes/
- Command exit code was 0

## Concepts
- MCP server configuration
- basic-memory
- hermes config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
