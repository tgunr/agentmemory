---
type: CommandRun
title: MCP server reconciliation and process status checked
description: Post-tool hook output from terminal command inspecting agent logs and MCP processes
resource: agentmemory://observation/obs_mxz2scwt_32acca7100a2
tags: ["MCP server reconciliation", "MCP server lifecycle", "docmost-mcp", "proceso MCP", "commandrun"]
timestamp: 2026-12-22T19:07:05.693865+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected ~/.hermes logs and running processes to verify MCP server state. The logs show reconciliation removed ollama-router and redmine, temporarily removed docmost, then re-added docmost after a protocol fallback. Multiple docmost-mcp and redmine-mcp processes are active along with socat proxies, indicating the MCP infrastructure is running despite some servers being disabled in config.

## Facts
- Agent memory enabled=True, cloudflare enabled=True, docmost enabled=None, redmine enabled=False, zen enabled=False, ollama-router enabled=False
- MCP servers ollama-router and redmine were removed/disconnected at 13:04:57; docmost removed at 13:05:59 then re-added at 13:07:02 with 11 tools registered
- docmost tools include: get_workspace, list_spaces, list_groups, list_pages, get_page, create_page, update_page, move_page, delete_page, delete_pages, search
- Running processes: three docmost-mcp node instances (PIDs 1485357, 2992062, 2993892), two redmine-mcp npx processes (PIDs 2992072, 2993924), socat listeners on ports 9701 and 9703 for docmost and zen
- Command ran with 19232ms duration, exit code 0, no error

## Concepts
- MCP server reconciliation
- MCP server lifecycle
- docmost-mcp
- proceso MCP

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
