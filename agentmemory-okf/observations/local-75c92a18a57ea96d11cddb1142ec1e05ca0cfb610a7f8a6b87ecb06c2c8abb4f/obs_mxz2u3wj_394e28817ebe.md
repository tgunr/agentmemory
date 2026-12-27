---
type: CommandRun
title: MCP process and reconcile log inspection at 13:08:26
description: Terminal command listing MCP-related processes and agent.log reconcile entries
resource: agentmemory://observation/obs_mxz2u3wj_394e28817ebe
tags: ["MCP server reconciliation", "process monitoring", "MCP client disconnection", "agentmemory standalone.mjs", "docmost-mcp", "commandrun"]
timestamp: 2026-12-22T19:08:27.331839+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command listed running MCP-related processes and recent MCP server reconciliation log entries. The output shows docmost-mcp, agentmemory standalone.mjs, basic-memory, and socat listener processes active, while agent.log reveals a sequence of MCP server disconnections (zen, ollama-router, redmine, docmost) followed by docmost being re-added at 13:07, indicating config-driven MCP server reconciliation is actively managing server lifecycles.

## Facts
- Command ran at 13:08:26 UTC on 2026-12-22, exit code 0
- Multiple docmost-mcp build/index.js processes running under parent PID 2976847 with RSS 105428-108996KB
- agentmemory standalone.mjs processes running with RSS ~52648-55872KB
- basic-memory python3 process PID 3537089 using 161908KB RSS, running 08:21:21
- socat TCP listeners on 127.0.0.1:9701 and 127.0.0.1:9703 under PID 10387
- MCP reconcile logs show zen removed at 13:03:53, ollama-router and redmine removed at 13:04:57, docmost removed at 13:05:59
- docmost was re-added in reconcile at 13:07:02,041 with removed=[] added=['docmost']
- Log file read: ~/.hermes/logs/agent.log

## Concepts
- MCP server reconciliation
- process monitoring
- MCP client disconnection
- agentmemory standalone.mjs
- docmost-mcp

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
