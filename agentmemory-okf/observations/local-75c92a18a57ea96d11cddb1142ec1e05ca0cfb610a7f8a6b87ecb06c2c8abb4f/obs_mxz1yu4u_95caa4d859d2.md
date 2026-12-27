---
type: FileRead
title: Read mcp_config.py MCP server config helpers
description: Lines 560-619 of hermes_cli/mcp_config.py
resource: agentmemory://observation/obs_mxz1yu4u_95caa4d859d2
tags: ["MCP config", "portable plugin servers", "tool filters", "OAuth state", "fileread"]
timestamp: 2026-12-22T18:44:08.334469+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

This section defines helpers for reading per-server tool and enabled overrides from plugin configuration, applying those overrides to portable MCP servers, and merging portable servers with user-configured servers. It also begins server_configs_with_sources, which discovers plugins and filters suspicious portable MCP servers.

## Facts
- get_mcp_tools_override reads plugins.mcp_tools.<server_name>.tools and normalizes it via normalize_mcp_tools_filter.
- get_mcp_enabled_override reads plugins.mcp_tools.<server_name>.enabled when it is a boolean.
- apply_portable_server_overrides overlays user tool filters, enabled state, and saved OAuth auth onto a portable server entry.
- server_configs_with_sources merges user mcp_servers with enabled portable plugin MCP servers and tracks plugin owners.
- The file has 1647 lines and this read was truncated after line 619.

## Concepts
- MCP config
- portable plugin servers
- tool filters
- OAuth state

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/mcp_config.py`

_Importance: 4 · Confidence: 1_
