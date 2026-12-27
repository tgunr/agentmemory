---
type: CommandRun
title: Disabled docmost MCP server and verified reconciliation
description: Hermes MCP management executed in ~/.hermes terminal
resource: agentmemory://observation/obs_mxz2r1i4_9feabc1714c9
tags: ["MCP server management", "Hermes CLI", "profile reconciliation", "commandrun"]
timestamp: 2026-12-22T19:06:04.252467+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The user disabled the docmost MCP server via the Hermes CLI in the ~/.hermes directory. After a 12-second sleep, grep of logs/agent.log confirmed the MCP reconciliation process removed docmost from active servers and added none. Historical log entries show prior reconciliations similarly removed zen, ollama-router, and redmine servers.

## Facts
- Command `hermes mcp disable docmost` ran successfully with output "✓ Disabled 'docmost'"
- Log confirmed: MCP server(s) docmost removed, disabled, or config changed; disconnecting
- run_profile_reconcile reported: removed=['docmost'] added=[] for default profile
- Earlier reconciliations removed zen, ollama-router, and redmine servers with no additions
- Command exited with code 0, no errors, duration 17541 ms

## Concepts
- MCP server management
- Hermes CLI
- profile reconciliation

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
