---
type: FileRead
title: Read Hermes config MCP server and toolset settings
description: Lines 805-849 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbkcsao_58b30198344e
tags: ["Hermes configuration", "MCP servers", "MCP tool filtering", "environment variable expansion", "fileread"]
timestamp: 2026-08-27T13:33:34.654501+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 2
confidence: 1
---
# Summary

The agent read a section of the Hermes configuration to inspect MCP server definitions and toolset behavior. This is relevant because enabled and disabled servers, environment variables, and excluded tools affect what tools are available and how the agent operates.

## Facts
- The read returned lines 805-849 of a 1146-line, 26354-byte config.yaml and was truncated; the next offset is 850.
- desktop.repo_scan_enabled is false, _config_version is 39, and group_sessions_per_user is true.
- known_plugin_toolsets lists cli: a2a and telegram: spotify.
- The agentmemory MCP server is enabled, running /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL http://localhost:3111 and AGENTMEMORY_SECRET set from ${AGENTMEMORY_SECRET}.
- comfyui MCP server is disabled and runs /Users/davec/.hermes/node/bin/comfyui-mcp.
- desktop-commander MCP uses npx -y @wonderwhy-er/desktop-commander and excludes read_file, read_multiple_files, write_file, create_directory, list_directory, move_file, get_file_info, edit_block, start_search, get_more_search_results, stop_search, and list_searches.
- git MCP uses uvx with mcp==1.2.0 and mcp-server-git==0.5.0.

## Concepts
- Hermes configuration
- MCP servers
- MCP tool filtering
- environment variable expansion

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
