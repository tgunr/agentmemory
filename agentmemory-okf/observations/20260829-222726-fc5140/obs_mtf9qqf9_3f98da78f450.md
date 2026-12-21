---
type: FileRead
title: Read Hermes config.yaml lines 90-149: memory settings and MCP servers
description: Inspect memory/prompt limits and configured MCP server entries
resource: agentmemory://observation/obs_mtf9qqf9_3f98da78f450
tags: ["MCP server configuration", "memory char limits", "env var interpolation in config", "tool exclusion lists", "agentmemory", "fileread"]
timestamp: 2026-08-30T03:47:34.337935+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The agent read a 60-line window (offset 90) of the Hermes default profile config to inspect memory subsystem limits and MCP server definitions. Only agentmemory is currently enabled; other servers (cloudflare, comfyui, desktop-commander, git, basic-memory, context7) are disabled, and desktop-commander explicitly excludes file/search tools. This confirms the active tooling surface and memory character limits for the profile.

## Facts
- Memory section settings: memory_enabled true, user_profile_enabled true, write_approval false, memory_char_limit 2200, user_char_limit 1375, provider builtin, flush_min_turns 6, nudge_interval 10
- mcp_servers.agentmemory is enabled: command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, env AGENTMEMORY_URL=http://localhost:3111 and AGENTMEMORY_SECRET from ${AGENTMEMORY_SECRET} variable interpolation
- Disabled MCP servers listed: cloudflare (url https://mcp.cloudflare.com/mcp, auth oauth), comfyui (/Users/davec/.hermes/node/bin/comfyui-mcp), desktop-commander (npx -y @wonderwhy-er/desktop-commander), git (uvx with mcp==1.2.0 and mcp-server-git==0.5.0), basic-memory (/Users/davec/.local/bin/basic-memory mcp)
- desktop-commander has tools.exclude for file and search tools: read_file, read_multiple_files, write_file, create_directory, list_directory, move_file, get_file_info, edit_block, start_search, get_more_search_results, stop_search, list_searches
- context7 server entry begins at line 146 (npx -y ...) but is truncated in this read
- File has 348 total lines, size 10242 bytes; read was truncated and next offset is 150

## Concepts
- MCP server configuration
- memory char limits
- env var interpolation in config
- tool exclusion lists
- agentmemory

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
