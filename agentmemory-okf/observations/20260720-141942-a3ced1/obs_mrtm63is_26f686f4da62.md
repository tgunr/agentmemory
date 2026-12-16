---
type: CommandRun
title: Inspect MCP server configurations
description: Analyzing opencode.jsonc for MCP server definitions
resource: agentmemory://observation/obs_mrtm63is_26f686f4da62
tags: ["MCP (Model Context Protocol)", "JSONC configuration", "local MCP servers", "commandrun"]
timestamp: 2026-07-20T19:24:48.337719+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

The agent ran a diagnostic node script to parse the MCP configuration file. This confirmed the existence and structure of the registered MCP servers and identified which ones have environment configurations.

## Facts
- The configuration file is located at /Users/davec/.config/opencode/opencode.jsonc
- Three MCP servers are configured: agentmemory, comfyui, and mcp-router
- All servers are of type 'local' and use array-based commands
- mcp-router is the only server that includes an 'environment' key

## Concepts
- MCP (Model Context Protocol)
- JSONC configuration
- local MCP servers

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`

_Importance: 5 · Confidence: 1_
