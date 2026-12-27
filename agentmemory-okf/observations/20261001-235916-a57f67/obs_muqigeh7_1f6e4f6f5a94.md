---
type: CommandRun
title: hermes mcp --help output captured
description: Terminal command listing MCP server management subcommands
resource: agentmemory://observation/obs_muqigeh7_1f6e4f6f5a94
tags: ["Model Context Protocol (MCP)", "hermes CLI MCP server management", "MCP server configuration", "commandrun"]
timestamp: 2026-10-02T05:16:39.112697+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The user ran hermes mcp --help to inspect the MCP management CLI surface. The output documents subcommands for serving Hermes over MCP, adding/removing/testing MCP servers, OAuth authentication flows, catalog browsing, and one-click installs. This establishes the available MCP integration capabilities for the Hermes tool.

## Facts
- Command executed: cd ~ && hermes mcp --help 2>&1 | head -25
- Exit code: 0
- Available subcommands: serve, add, remove/rm, list/ls, test, configure/config, login, reauth, picker, catalog, install
- hermes mcp manages MCP server connections and runs Hermes as an MCP server exposing conversations via Model Context Protocol

## Concepts
- Model Context Protocol (MCP)
- hermes CLI MCP server management
- MCP server configuration

_Importance: 3 · Confidence: 1_
