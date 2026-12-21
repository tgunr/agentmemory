---
type: CommandRun
title: Verified agentmemory_observer toolset config in Hermes
description: Ran grep on ~/.hermes/config.yaml and probed localhost:3111 health endpoints
resource: agentmemory://observation/obs_mtbkktpv_a1bef678cfe5
tags: ["MCP server configuration", "agentmemory_observer toolset", "Hermes config.yaml", "commandrun"]
timestamp: 2026-08-27T13:39:49.744979+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Checked whether the agentmemory_observer toolset is enabled in the Hermes config and whether a standalone MCP server is reachable on port 3111. The config confirms agentmemory is the provider with the observer toolset listed, but no health server is currently responding on localhost:3111.

## Facts
- config.yaml line 490: provider: agentmemory
- config.yaml line 815-816: agentmemory command is /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- config.yaml line 1101: agentmemory_observer is listed (likely under enabled toolsets)
- curl to http://localhost:3111/memory/health and /health returned empty (no server responding)
- Working directory was /Users/davec/.hermes; exit code 0

## Concepts
- MCP server configuration
- agentmemory_observer toolset
- Hermes config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
