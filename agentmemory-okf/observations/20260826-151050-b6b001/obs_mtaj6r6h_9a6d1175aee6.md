---
type: FileRead
title: Read hermes config.yaml MCP server section (lines 800-839)
description: Partial read of /Users/davec/.hermes/config.yaml (1168 lines total) to inspect MCP server definitions
resource: agentmemory://observation/obs_mtaj6r6h_9a6d1175aee6
tags: ["MCP server configuration", "hermes config.yaml", "agentmemory MCP", "desktop-commander tool exclusion", "plugin toolsets", "feature flags / config versioning", "fileread"]
timestamp: 2026-08-26T20:13:07.478166+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

The agent read lines 800-839 of the hermes config file to inspect MCP server definitions and related feature toggles. Key findings: agentmemory MCP is enabled pointing at a local standalone.mjs with a secret env var, comfyui MCP is disabled, and desktop-commander has filesystem/search tools excluded. The read was truncated, so continuing from offset 840 would be needed for the rest of the mcp_servers block.

## Facts
- Config file has 1168 total lines, 28264 bytes; read showed lines 800-839 of 1168 (truncated, next offset=840)
- _config_version: 39
- paste_collapse_threshold_fallback: 5 and paste_collapse_char_threshold: 2000
- desktop.repo_scan_enabled: false
- group_sessions_per_user: true
- known_plugin_toolsets: cli includes a2a; telegram includes spotify
- mcp_servers.agentmemory: enabled true, command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, env AGENTMEMORY_URL=http://localhost:3111, AGENTMEMORY_SECRET present (redacted)
- mcp_servers.comfyui: enabled false, command /Users/davec/.hermes/node/bin/comfyui-mcp
- mcp_servers.desktop-commander: command npx with args -y @wonderwhy-er/desktop-commander; tools.exclude lists read_file, read_multiple_files, write_file, create_directory, list_directory, move_file, get_file_info, edit_block, start_search, get_more_search_results, stop_search

## Concepts
- MCP server configuration
- hermes config.yaml
- agentmemory MCP
- desktop-commander tool exclusion
- plugin toolsets
- feature flags / config versioning

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
