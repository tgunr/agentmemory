---
type: CommandRun
title: Grep MCP config keys in hermes config_defaults.py
description: Inspected ~/.hermes/hermes-agent/hermes_cli/config_defaults.py for MCP-related default settings
resource: agentmemory://observation/obs_mxz2er9j_6a96d9dce884
tags: ["MCP (Model Context Protocol)", "config defaults", "MCP auto-reload via CLI watcher", "/reload mcp and prompt cache invalidation", "MCP toolset inheritance", "per-server MCP include/exclude overrides", "commandrun"]
timestamp: 2026-12-22T18:56:31.111865+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent config defaults for MCP-related keys to understand discovery timeouts, auto-reload behavior, and tool-set configuration. The results reveal several distinct MCP configuration layers and reload semantics relevant to runtime behavior.

## Facts
- Line 515: "mcp_discovery_timeout" default is 1.5
- Line 520: "mcp_single_query_discovery_timeout" default is 15.0
- Line 521: a "mcp" section is defined for MCP runtime behavior, distinct from "mcp_servers" (definitions) and auxiliary.mcp
- Lines 522-528: MCP connections auto-reload when config.yaml's mcp_servers changes via a CLI watcher; /reload mcp guidance is printed on change
- Line 751: "mcp" appears as _aux(30) in an auxiliary settings section
- Line 1300: "inherit_mcp_toolsets" defaults to True
- Lines 1632-1633: /reload mcp confirms before rebuilding the MCP tool set and invalidates the prompt cache; "Always Approve" maps to false
- Line 1676: "mcp_tools" defaults to {} for per-server include/exclude overrides of plugin MCP servers

## Concepts
- MCP (Model Context Protocol)
- config defaults
- MCP auto-reload via CLI watcher
- /reload mcp and prompt cache invalidation
- MCP toolset inheritance
- per-server MCP include/exclude overrides

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 2 · Confidence: 1_
