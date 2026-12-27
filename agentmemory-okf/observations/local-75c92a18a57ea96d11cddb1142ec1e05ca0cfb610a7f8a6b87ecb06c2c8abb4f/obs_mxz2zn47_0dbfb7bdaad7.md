---
type: CommandRun
title: Hermes MCP server reconciliation and status check
description: Terminal command in ~/.hermes checking logs, processes, and MCP list
resource: agentmemory://observation/obs_mxz2zn47_0dbfb7bdaad7
tags: ["MCP server reconciliation", "Hermes MCP management", "servidor MCP", "commandrun"]
timestamp: 2026-12-22T19:12:45.511733+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command checked Hermes MCP server status by grepping agent.log for reconciliation events, listing matching processes, and running hermes mcp list. The logs show docmost was added then removed during profile reconciliation, while the current enabled servers are agentmemory, cloudflare, and docmost. This confirms the MCP server lifecycle and current runtime state.

## Facts
- Command ran for 10699ms with exit code 0 and no error
- Logs show MCP registered 11 tool(s) from 1 server(s) at 2026-12-22 13:07:02
- MCP reconciliation added 'docmost' server, then later removed it at 13:12:05
- Running processes include agentmemory standalone.mjs, docmost-mcp, basic-memory, and socat listeners on ports 9701/9703
- Final MCP list shows agentmemory, cloudflare, and docmost as enabled; all others disabled
- docmost MCP server path: /usr/bin/node /opt/mcp/docmost-mcp/build/index.js

## Concepts
- MCP server reconciliation
- Hermes MCP management
- servidor MCP

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
