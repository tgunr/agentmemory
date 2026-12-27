---
type: FileRead
title: Read MCP config CLI code (cmd_mcp_remove, cmd_mcp_list)
description: Lines 1060-1120 of hermes-agent/hermes_cli/mcp_config.py
resource: agentmemory://observation/obs_mxz2jtqw_62e9bd3c4ddd
tags: ["MCP server management", "OAuth token cleanup", "CLI command implementation", "fileread"]
timestamp: 2026-12-22T19:00:27.608179+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

Viewed a section of the MCP config CLI module covering server removal and listing commands. Removal handles config deletion, OAuth token cleanup, and client binding reset. Listing supports both JSON and human-readable table output with redacted sensitive targets.

## Facts
- cmd_mcp_remove checks server existence via _lookup_server, prompts confirmation, calls _remove_mcp_server, cleans up OAuth tokens via get_manager().remove(name), and calls HermesTokenStorage(name).forget_configured_client()
- cmd_mcp_list supports --as_json flag, printing name, transport (http/stdio), redacted target, and enabled status as JSON
- cmd_mcp_list prints formatted table with columns Name, Transport, Tools, Status when no servers configured shows help hints for add command

## Concepts
- MCP server management
- OAuth token cleanup
- CLI command implementation

## Files
- `~/.hermes/hermes-agent/hermes_cli/mcp_config.py`

_Importance: 4 · Confidence: 1_
