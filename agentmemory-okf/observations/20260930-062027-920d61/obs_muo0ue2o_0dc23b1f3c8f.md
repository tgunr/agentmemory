---
type: CommandRun
title: Debug MCP server logs and port usage
description: Investigating 'Failed to parse JSONRPC' and port prober locations
resource: agentmemory://observation/obs_muo0ue2o_0dc23b1f3c8f
tags: ["MCP server", "JSONRPC", "log analysis", "commandrun"]
timestamp: 2026-09-30T11:28:06.332373+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to identify which MCP server might be causing JSON-RPC parsing errors by checking recent server starts. The search for specific port patterns (3025-3035) and error strings returned mostly irrelevant matches in node_modules and vendor libraries.

## Facts
- MCP servers currently running include 'browser-tools', 'iMCP', 'sequential-thinking', 'redmine', 'docmost', and 'Homebrew'.
- Search for ports 3025, 3028, or 3035 in the agent source did not yield direct matches in the first 10 results.
- 'Error checking' grep results pointed towards three.js and debugpy internals rather than agent logic.

## Concepts
- MCP server
- JSONRPC
- log analysis

## Files
- `~/.hermes/logs/mcp-stderr.log`
- `~/.hermes/hermes-agent/tools/terminal_tool_result.py`
- `~/.hermes/hermes-agent/tools/process_registry.py`

_Importance: 4 · Confidence: 1_
