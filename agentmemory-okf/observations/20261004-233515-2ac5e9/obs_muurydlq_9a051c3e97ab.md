---
type: discovery
title: Identify plugin loading mechanism
description: Searching for runtime plugin registration and discovery patterns
resource: agentmemory://observation/obs_muurydlq_9a051c3e97ab
tags: ["plugin architecture", "runtime hook registration", "MCP (Model Context Protocol)", "plugin discovery", "discovery"]
timestamp: 2026-10-05T04:53:39.034892+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 6
confidence: 1
---
# Summary

The agent executed a grep command to locate how plugins and hooks are registered at runtime. This helps understand the extensibility architecture of the Hermes agent and identifies the core plugin management files.

## Facts
- Search focused on 'register_hook', 'load_plugins', and 'discover_plugins' in Python files.
- Found plugin management in './hermes_cli/plugins.py' and './hermes_cli/plugins_ledger.py'.
- Other relevant files include './tools/skills_tool.py' and './tools/mcp_tool_config.py'.

## Concepts
- plugin architecture
- runtime hook registration
- MCP (Model Context Protocol)
- plugin discovery

## Files
- `./hermes_cli/plugins.py`
- `./hermes_cli/plugins_ledger.py`
- `./tools/skills_tool.py`
- `./tools/mcp_tool_config.py`

_Importance: 6 · Confidence: 1_
