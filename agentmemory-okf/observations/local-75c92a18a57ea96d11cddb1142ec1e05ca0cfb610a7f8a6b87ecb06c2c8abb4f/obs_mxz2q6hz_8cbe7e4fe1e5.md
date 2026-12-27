---
type: CommandRun
title: MCP server memory and process check
description: Terminal command listing running MCP server processes with RSS memory
resource: agentmemory://observation/obs_mxz2q6hz_8cbe7e4fe1e5
tags: ["MCP server", "process memory monitoring", "socat", "agentmemory", "docmost-mcp", "redmine-mcp-server", "zen-mcp-server", "commandrun"]
timestamp: 2026-12-22T19:05:24.071391+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A terminal command monitored running MCP server processes by checking PID, RSS memory, elapsed time, and command arguments. The output revealed multiple concurrent instances of docmost-mcp (~107MB), agentmemory standalone.mjs (~53MB), and redmine-mcp-server (~56MB), along with long-running socat proxy listeners for docmost-mcp and zen-mcp-server that have been active for over three days.

## Facts
- Command executed at 13:05:08, ran ps after a 15-second sleep to list matching processes
- docmost-mcp/build/index.js processes: approximately 106-108MB RSS each, multiple instances running
- agentmemory/dist/standalone.mjs processes: approximately 52-56MB RSS each, multiple instances running
- redmine-mcp-server processes: approximately 55-57MB RSS each, multiple instances running
- socat process on TCP port 9701 for docmost-mcp running for 3-22:06:26 (over 3 days)
- socat process on TCP port 9703 for zen-mcp-server running for 3-22:06:24 (over 3 days)
- Command exit code 0, no error output

## Concepts
- MCP server
- process memory monitoring
- socat
- agentmemory
- docmost-mcp
- redmine-mcp-server
- zen-mcp-server

## Files
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`
- `/home/davec/.npm/_npx/9f608c2bd9ce4a78/node_modules/.bin/redmine-mcp-server`

_Importance: 3 · Confidence: 1_
