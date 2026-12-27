---
type: CommandRun
title: AgentMemory MCP server config and process status check
description: Diagnostic command run via terminal hook post_tool_call
resource: agentmemory://observation/obs_mtf3zrz6_d291533b8a35
tags: ["MCP server configuration", "Hermes agent profile", "agentmemory", "mcp_stdio_watchdog", "commandrun"]
timestamp: 2026-08-30T01:06:38.558857+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command inspected the Hermes default profile config, running processes, and MCP stderr logs for agentmemory. Although the config marks agentmemory as disabled (enabled: False), multiple standalone.mjs node processes are actively running under watchdog scripts, and the logs contain numerous network handler connectionClosed errors from the iMCP server.

## Facts
- agentmemory entry in /Users/davec/.hermes/profiles/default/config.yaml: command='/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs', enabled=False
- agentmemory env: AGENTMEMORY_URL=http://localhost:3111, AGENTMEMORY_SECRET=${AGENTMEMORY_SECRET}
- Multiple node standalone.mjs processes running (PIDs 8219, 70389, 77842), each supervised by an mcp_stdio_watchdog.py watchdog process
- MCP logs show repeated [imcp_server] Network handler failed: connectionClosed errors from me.mattt.iMCP.server dated 2026-08-29T20:02:03-0500

## Concepts
- MCP server configuration
- Hermes agent profile
- agentmemory
- mcp_stdio_watchdog

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.hermes/logs/mcp-stderr.log`

_Importance: 4 · Confidence: 1_
