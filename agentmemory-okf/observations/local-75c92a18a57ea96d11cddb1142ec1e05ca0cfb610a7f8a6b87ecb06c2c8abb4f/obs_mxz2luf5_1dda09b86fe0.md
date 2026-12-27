---
type: CommandRun
title: Extracted save_mcp_server_enabled function implementation
description: grep output from hermes_cli/mcp_config.py showing MCP server persistence logic
resource: agentmemory://observation/obs_mxz2luf5_1dda09b86fe0
tags: ["MCP server configuration persistence", "atomic config replace", "plugin state locking", "managed install permission checks", "commandrun"]
timestamp: 2026-12-22T19:02:01.793358+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted the save_mcp_server_enabled function from hermes_cli/mcp_config.py (lines 711-765). The function manages MCP server enable/disable persistence, distinguishing between plugin-provided servers (stored under plugins.mcp_tools) and config-based servers (stored under mcp_servers.{name}.enabled), with guards for managed installs and administrator-managed keys, using atomic config replacement for writes.

## Facts
- Function save_mcp_server_enabled(name: str, enabled: bool) -> bool defined at line 711 in ~/.hermes/hermes-agent/hermes_cli/mcp_config.py
- Function persists enabled/disabled state for config or plugin-provided MCP servers, raises KeyError if server not found
- Rejects changes when config_mod.is_managed() or managed_scope.is_key_managed(managed_key) with PermissionError
- Handles plugin-provided servers under plugins.mcp_tools.{name} key with _locked_plugin_state and _CONFIG_LOCK
- Handles config-based servers under mcp_servers.{name}.enabled key using write_mcp_server_enabled from tools.mcp.models
- Uses config_mod.atomic_config_replace(config_path, raw_cfg) for safe config writes
- Command completed successfully (exit_code: 0, is_error: false, duration_ms: 161)

## Concepts
- MCP server configuration persistence
- atomic config replace
- plugin state locking
- managed install permission checks

## Files
- `~/.hermes/hermes-agent/hermes_cli/mcp_config.py`

_Importance: 5 · Confidence: 1_
