---
type: FileRead
title: Read Hermes Agent native MCP client reference doc
description: references/native-mcp.md from the hermes-agent skill
resource: agentmemory://observation/obs_mxmak8hh_362312920faa
tags: ["MCP client", "stdio transport", "HTTP transport", "tool discovery", "Hermes Agent configuration", "fileread"]
timestamp: 2026-12-13T20:23:43.349384+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The agent read the native MCP client reference for the hermes-agent skill. It documents how to configure MCP servers in ~/.hermes/config.yaml with stdio or HTTP transports, the available config options and defaults, prerequisites, and how discovered tools are prefixed and injected into all platform toolsets at startup.

## Facts
- Hermes Agent has a built-in MCP client that connects to MCP servers at startup, discovers their tools, and registers them with the prefix mcp_<server_name>_*
- MCP tools appear as first-class tools alongside built-in tools like terminal and read_file; no bridge CLI needed
- Prerequisites: mcp Python package (optional, pip install mcp), Node.js for npx-based servers, uv for uvx-based servers
- Configuration lives in ~/.hermes/config.yaml under the mcp_servers key; two transports supported: stdio (command + args) and HTTP (url)
- Stdio config options: command (required), args (default []), env (default {}), timeout (default 120s), connect_timeout (default 60s)
- HTTP config options: url (required), headers (optional), timeout (default 120s), connect_timeout (default 60s)
- Tools are auto-discovered and injected into all platform toolsets on startup
- For ad-hoc one-off MCP tool calls without configuration, use the mcporter skill instead

## Concepts
- MCP client
- stdio transport
- HTTP transport
- tool discovery
- Hermes Agent configuration

## Files
- `references/native-mcp.md`

_Importance: 4 · Confidence: 1_
