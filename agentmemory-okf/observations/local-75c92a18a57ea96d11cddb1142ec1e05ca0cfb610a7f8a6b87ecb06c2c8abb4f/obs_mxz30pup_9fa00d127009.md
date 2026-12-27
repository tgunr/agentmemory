---
type: CommandRun
title: MCP server docmost reconciliation and process status
description: Terminal check of ~/.hermes logs and running MCP-related processes
resource: agentmemory://observation/obs_mxz30pup_9fa00d127009
tags: ["MCP server reconciliation", "stdio MCP client", "legacy initialize fallback", "プロセス監視", "commandrun"]
timestamp: 2026-12-22T19:13:35.713281+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The terminal command inspected MCP logs and process state in ~/.hermes. The docmost MCP server experienced repeated discovery rejections before successfully registering 11 tools and being reconciled into the default MCP profile. Multiple docmost-mcp, agentmemory, basic-memory, and socat processes are currently active.

## Facts
- Command ran at 13:13:35 on 2026-12-22 in ~/.hermes, grepping logs/agent.log for reconcile, tool registration, MCP server, and docmost
- Docmost MCP server initially rejected server/discover with "Method not found" under protocol=auto, falling back to legacy initialize at 12:46:42, 12:51:36, and 13:13:09
- Docmost registered 11 tools at 13:13:10: get_workspace, list_spaces, list_groups, list_pages, get_page, create_page, update_page, move_page, delete_page, delete_pages, search
- MCP profile reconciliation removed docmost at 13:12:05 then re-added docmost at 13:13:10 under the default profile
- Running docmost-mcp processes: PIDs 1509707, 2992062, 2993892 executing /usr/bin/node /opt/mcp/docmost-mcp/build/index.js
- Running agentmemory processes: PIDs 2992050, 2993883, 2995085 executing node /opt/mcp/agentmemory/dist/standalone.mjs
- Running basic-memory process: PID 3537089 executing /home/davec/.local/share/uv/tools/basic-memory/bin/pyth
- Socat listeners on TCP 127.0.0.1:9701 (PID 3852475) and 127.0.0.1:9703 (PID 3852566)

## Concepts
- MCP server reconciliation
- stdio MCP client
- legacy initialize fallback
- プロセス監視

## Files
- `~/.hermes/logs/agent.log`
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
