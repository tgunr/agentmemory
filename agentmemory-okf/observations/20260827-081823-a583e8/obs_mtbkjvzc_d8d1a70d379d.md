---
type: FileRead
title: Read Hermes config.yaml MCP and plugin toolset section
description: Read lines 808-847 of /Users/davec/.hermes/config.yaml (offset 808, limit 40)
resource: agentmemory://observation/obs_mtbkjvzc_d8d1a70d379d
tags: ["MCP server configuration", "YAML config file", "plugin toolsets", "Hermes config", "fileread"]
timestamp: 2026-08-27T13:39:06.021970+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

Read a truncated section of the Hermes configuration file revealing MCP server definitions and known plugin toolsets. The read covered lines 808-847 of 1146 and was cut off, with a hint to continue at offset 848. The config includes enabled/disabled MCP servers, environment variable references, and tool exclusions for desktop-commander.

## Facts
- File: /Users/davec/.hermes/config.yaml, total_lines: 1146, file_size: 26354 bytes
- Content shows group_sessions_per_user: true
- known_plugin_toolsets: cli uses [a2a], telegram uses [spotify]
- mcp_servers configured: agentmemory (enabled, command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, env AGENTMEMORY_URL http://localhost:3111, AGENTMEMORY_SECRET var), comfyui (disabled), desktop-commander (npx @wonderwhy-er/desktop-commander with many tool exclusions), git (uvx --with mcp==1.2.0)
- Output truncated at line 847; hint suggests offset=848 to continue

## Concepts
- MCP server configuration
- YAML config file
- plugin toolsets
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
