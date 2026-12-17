---
type: discovery
title: System Process and MCP Configuration Audit
description: Investigating running MCP servers and Hermes configuration
resource: agentmemory://observation/obs_mt7xo6r9_24e2b81265aa
tags: ["Model Context Protocol (MCP)", "process management", "stdio watchdog", "Hermes agent", "discovery"]
timestamp: 2026-08-25T00:35:16.914245+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 5
confidence: 1
---
# Summary

The command inspected active processes to identify running Model Context Protocol (MCP) servers and check for their presence in Hermes configurations. It confirmed that agentmemory and docmost-mcp are active and being managed by the Hermes watchdog process.

## Facts
- Multiple imcp-server processes are running via /Applications/iMCP.app
- agentmemory MCP server is running from /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- docmost-mcp is running from /Users/davec/MCP_Local/docmost-mcp/build/index.js
- Hermes uses mcp_stdio_watchdog.py to manage MCP server lifecycles via PPID 94248
- Other running MCP servers include browser-tools-mcp, redmine-mcp-server, and context7-mcp

## Concepts
- Model Context Protocol (MCP)
- process management
- stdio watchdog
- Hermes agent

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/MCP_Local/docmost-mcp/build/index.js`
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 5 · Confidence: 1_
