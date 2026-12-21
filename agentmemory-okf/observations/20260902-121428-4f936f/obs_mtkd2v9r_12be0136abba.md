---
type: FileRead
title: Read Hermes MCP server configuration section
description: Read lines 915-1050 of /Users/davec/.hermes/config.yaml covering mcp_servers
resource: agentmemory://observation/obs_mtkd2v9r_12be0136abba
tags: ["MCP servers", "Hermes config.yaml", "tool enable/disable", "MCP server command and env configuration", "fileread"]
timestamp: 2026-09-02T17:19:50.218478+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 2
confidence: 1
---
# Summary

The agent read the MCP server configuration section of Hermes config.yaml. It identified which MCP servers are enabled and how the disabled ones are defined, which is relevant for understanding available tooling and server startup.

## Facts
- Read /Users/davec/.hermes/config.yaml from line 915 through 1050; output was truncated after the zen server entry.
- Enabled MCP servers: agentmemory, basic-memory, and docmost.
- agentmemory runs /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL http://localhost:3111 and AGENTMEMORY_SECRET from environment.
- basic-memory runs /Users/davec/.local/bin/basic-memory mcp and is enabled.
- docmost runs /opt/homebrew/bin/node /Users/davec/MCP_Local/docmost-mcp/build/index.js, enabled, with DOCMOST_API_URL http://pve.local:4000; DOCMOST credentials come from environment variables.
- Disabled MCP servers include comfyui, desktop-commander, git, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, and zen.
- desktop-commander is disabled and excludes many file/search tools including read_file, read_multiple_files, write_file, create_directory, list_directory, move_file, get_file_info, edit_block, start_search, get_more_search_results, stop_search, and list_searches.
- git is configured via uvx with mcp==1.2.0 and mcp-server-git==0.5.0 but disabled.
- atlassian is configured with uvx mcp-atlassian==0.11.12 and disabled; redmine uses npx @onozaty/redmine-mcp-server and is disabled.
- Other disabled entries: comfyui, context7 uses @upstash/context7-mcp@latest, brave-search uses @modelcontextprotocol/server-brave-search, apple-mcp uses bunx @dhravya/apple-mcp@latest, macos-community uses npx @mcp-get-community/server-macos, browser-tools uses /opt/homebrew/bin/browser-tools-mcp, iMCP runs /Applications/iMCP.app/Contents/MacOS/imcp-server, sequential-thinking uses @modelcontextprotocol/server-sequential-thinking, puppeteer uses @modelcontextprotocol/server-puppeteer, and zen uses /Users/davec/MCP_Local/zen-mcp-server/.zen_venv/bin/python /Users/davec/MCP_Local/zen-mcp-server/server.py.

## Concepts
- MCP servers
- Hermes config.yaml
- tool enable/disable
- MCP server command and env configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
