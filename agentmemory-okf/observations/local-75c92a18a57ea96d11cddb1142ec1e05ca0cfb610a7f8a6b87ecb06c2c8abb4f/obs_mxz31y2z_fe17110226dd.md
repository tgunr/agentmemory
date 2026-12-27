---
type: CommandRun
title: Hermes MCP server configuration and process status check
description: Ran in ~/.hermes to inspect enabled MCP servers, live prompt, and running processes
resource: agentmemory://observation/obs_mxz31y2z_fe17110226dd
tags: ["MCP server configuration", "agentmemory", "docmost-mcp", "system prompt", "process monitoring", "commandrun"]
timestamp: 2026-12-22T19:14:33.035096+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command was executed in ~/.hermes to verify which MCP servers are enabled in config.yaml, inspect the live system prompt from state.db SQLite database, and list running MCP-related processes. The output confirms agentmemory, cloudflare, and docmost are enabled while redmine, zen, and ollama-router are disabled. The live prompt contains 81KB of tool definitions across 6 tool groups totaling 3179 searchable tools. Several node processes for docmost-mcp and agentmemory are active, along with socat port listeners.

## Facts
- Enabled MCP servers from config.yaml: agentmemory=True, cloudflare=True, docmost=True, redmine=False, zen=False, ollama-router=False
- Enabled set (not explicitly disabled): ['agentmemory', 'cloudflare', 'docmost']
- Live prompt tools JSON size: 81074 bytes; groups: agentmemory, desktop_ui, docmost, personal_assistant, reminders_kanban, whiteboard
- Total searchable tools count: 3179
- Running processes include multiple docmost-mcp instances, agentmemory standalone.mjs instances, and socat listeners on ports 9701 and 9703
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- MCP server configuration
- agentmemory
- docmost-mcp
- system prompt
- process monitoring

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
