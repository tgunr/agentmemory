---
type: discovery
title: Verify agentmemory installation and MCP configuration
description: Checking for standalone bundle and MCP server registration
resource: agentmemory://observation/obs_mtbk9ctw_1af0d660b575
tags: ["MCP server", "Model Context Protocol", "standalone bundle", "discovery"]
timestamp: 2026-08-27T13:30:54.642282+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The agent verified the existence of the agentmemory standalone distribution and confirmed its registration within the Hermes MCP configuration. This ensures the tool is available for use as a Model Context Protocol server.

## Facts
- Standalone bundle exists at /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- agentmemory is configured as an MCP server in /Users/davec/.hermes/config.yaml on line 816
- The MCP server command points directly to the standalone.mjs file

## Concepts
- MCP server
- Model Context Protocol
- standalone bundle

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
