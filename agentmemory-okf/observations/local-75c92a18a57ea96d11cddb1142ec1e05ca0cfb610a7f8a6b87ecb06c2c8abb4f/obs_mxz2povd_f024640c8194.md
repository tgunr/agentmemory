---
type: CommandRun
title: MCP server removal events found in agent logs
description: grep search in ~/.hermes/logs/agent.log for reconcile/disconnect events
resource: agentmemory://observation/obs_mxz2povd_f024640c8194
tags: ["MCP server reconciliation", "agent logs", "profile reconcile", "MCP client disconnect", "commandrun"]
timestamp: 2026-12-22T19:05:01.225179+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes agent log for MCP server reconciliation and disconnection events. The grep found that MCP servers zen, ollama-router, and redmine were removed or had config changes, triggering client disconnections. The profile reconcile process confirmed these removals with no new servers added, indicating MCP server pruning occurred on 2026-12-22.

## Facts
- Terminal command ran for 483ms with exit code 0 and no error
- Searched ~/.hermes/logs/agent.log for patterns: reconcile, mcp.*disabl/remov/stop/shut, dropped
- MCP server "zen" removed/disconnected at 2026-12-22 13:03:53
- MCP servers "ollama-router" and "redmine" removed/disconnected at 2026-12-22 13:04:57
- Profile reconcile confirmed removals with no additions: removed=['zen'] and removed=['ollama-router', 'redmine']
- tool_call_id: call_5566c2028573dd57a4b9d92e

## Concepts
- MCP server reconciliation
- agent logs
- profile reconcile
- MCP client disconnect

## Files
- `~/.hermes/logs/agent.log`

_Importance: 4 · Confidence: 1_
