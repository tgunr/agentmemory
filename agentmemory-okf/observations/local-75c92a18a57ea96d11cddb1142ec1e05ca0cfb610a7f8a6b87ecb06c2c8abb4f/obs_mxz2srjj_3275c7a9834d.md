---
type: CommandRun
title: MCP server process status and agent log diagnostics
description: Terminal command listing MCP-related processes and redmine/zen/ollama-router logs
resource: agentmemory://observation/obs_mxz2srjj_3275c7a9834d
tags: ["MCP server process monitoring", "agentmemory standalone.mjs", "docmost-mcp", "MCP server/discover protocol fallback", "gateway profile reconciliation", "commandrun"]
timestamp: 2026-12-22T19:07:24.655091+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command listed running MCP-related processes and checked agent logs for redmine, zen, and ollama-router activity. The output shows several docmost-mcp and agentmemory processes active, while zen, redmine, and ollama-router MCP servers have been disconnected and removed due to initialization failures and configuration changes. Logs confirm server/discover rejections and timeouts for zen and ollama-router before their removal.

## Facts
- Multiple docmost-mcp node processes running under PPID 2976847, each using approximately 108MB RSS
- Multiple agentmemory standalone.mjs node processes running, each using approximately 52-59MB RSS
- basic-memory python3 process running using approximately 161MB RSS with elapsed time 08:20:18
- socat processes listening on TCP ports 9701 and 9703 bound to 127.0.0.1
- zen MCP server disconnected and removed at 13:03:53 due to configuration change
- ollama-router and redmine MCP servers removed at 13:04:57 during profile reconciliation
- Agent status: agentmemory enabled=True, cloudflare enabled=True, docmost enabled=None, redmine enabled=False, zen enabled=False, ollama-router enabled=False
- zen server/discover rejected with Invalid request parameters; ollama-router server/discover timed out

## Concepts
- MCP server process monitoring
- agentmemory standalone.mjs
- docmost-mcp
- MCP server/discover protocol fallback
- gateway profile reconciliation

## Files
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
