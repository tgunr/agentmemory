---
type: CommandRun
title: Checked MCP server processes and hermes gateway status
description: Terminal command listing MCP-related processes and gateway PID
resource: agentmemory://observation/obs_mxz2skbc_7d9a812d74cd
tags: ["MCP servers", "hermes gateway", "process monitoring", "プロセス監視", "commandrun"]
timestamp: 2026-12-22T19:07:15.288947+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to list running MCP-related processes and retrieve the hermes gateway PID. The output confirms the hermes gateway (PID 2976847) is active and supervising multiple MCP server child processes including docmost-mcp, redmine-mcp, agentmemory, and mcp-serv, along with socat port forwarders and a basic-memory Python process.

## Facts
- Hermes gateway PID is 2976847, running /home/davec/.hermes/hermes-agent/hermes_cli/main.py gateway run
- Multiple MCP server child processes run under gateway PID 2976847 including docmost-mcp, redmine-mcp, agentmemory standalone.mjs, and mcp-serv
- docmost-mcp processes use /opt/mcp/docmost-mcp/build/index.js with ~105-109MB RSS
- agentmemory standalone.mjs processes run from /opt/mcp/agentmemory/dist/standalone.mjs with ~52-55MB RSS
- socat processes forward TCP ports 9701 and 9703 on 127.0.0.1
- basic-memory python process runs from /home/davec/.local/share/uv/tools/basic-memory/bin/python3 with ~161MB RSS
- Command completed successfully with status ok and no error message

## Concepts
- MCP servers
- hermes gateway
- process monitoring
- プロセス監視

## Files
- `/home/davec/.hermes/gateway.pid`
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
