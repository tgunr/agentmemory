---
type: CommandRun
title: Enabled docmost MCP server via hermes CLI
description: MCP server configuration change and reconciliation check
resource: agentmemory://observation/obs_mxz2rsfy_7e92fa2eb1ec
tags: ["MCP server management", "hermes mcp enable/list commands", "Model Context Protocol reconciliation", "commandrun"]
timestamp: 2026-12-22T19:06:39.166560+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The user ran a hermes CLI command to enable the docmost MCP server, waited 15 seconds, then listed MCP servers and checked reconciliation logs. The output confirms docmost is now enabled alongside agentmemory and cloudflare, while redmine, zen, and ollama-router remain disabled. The logs reveal prior reconciliation events that removed ollama-router, redmine, and docmost, indicating the enable action reconnected docmost after it had been disconnected.

## Facts
- Command executed: hermes mcp enable docmost, followed by hermes mcp list filtered for agentmemory, cloudflare, docmost, redmine, zen, ollama-router
- docmost successfully enabled; shown as /usr/bin/node /opt/mcp/do... all ✓ enabled
- agentmemory enabled, cloudflare enabled (excluded -33), redmine disabled, zen disabled, ollama-router disabled
- Logs show MCP reconciliation previously removed ollama-router, redmine, and docmost from default profile
- Command duration 22815ms, exit code 0, no error
- Working directory: ~/.hermes; log file: logs/agent.log

## Concepts
- MCP server management
- hermes mcp enable/list commands
- Model Context Protocol reconciliation

## Files
- `~/.hermes`
- `logs/agent.log`

_Importance: 5 · Confidence: 1_
