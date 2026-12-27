---
type: CommandRun
title: MCP docmost server reconciliation and process inspection
description: Ran from ~/.hermes checking agent.log and active MCP processes
resource: agentmemory://observation/obs_mxz2zymw_dc3d54b237f0
tags: ["MCP server", "server reconciliation", "docmost", "agent memory", "process monitoring", "commandrun"]
timestamp: 2026-12-22T19:13:00.440300+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected ~/.hermes/logs/agent.log and running processes to verify MCP server status. The logs show docmost was registered with 11 tools at 13:07:02, then removed at 13:12:05 during profile reconciliation. Multiple MCP-related processes remain active including agentmemory, docmost-mcp, npx modules, basic-memory, and socat TCP listeners.

## Facts
- Command ran from ~/.hermes, grepping logs/agent.log for reconcile/registered tool/MCP server events
- docmost MCP server registered 11 tools at 2026-12-22 13:07:02 including get_workspace, list_spaces, list_groups, list_pages, get_page, create_page, update_page, move_page, delete_page, delete_pages, search
- docmost MCP server was removed at 13:12:05 during config reconciliation: removed=['docmost'] added=[]
- Active processes include 3 agentmemory standalone.mjs instances, 2 docmost-mcp build/index.js instances, 3 npx node_module instances, basic-memory python process, and socat listeners on ports 9701 and 9703
- Command exit code was 0, duration 5291ms, no errors

## Concepts
- MCP server
- server reconciliation
- docmost
- agent memory
- process monitoring

## Files
- `~/.hermes/logs/agent.log`

_Importance: 4 · Confidence: 1_
