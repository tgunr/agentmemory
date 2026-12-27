---
type: discovery
title: MCP server process inventory and memory usage
description: Terminal process snapshot of Model Context Protocol infrastructure
resource: agentmemory://observation/obs_mxz2pj0e_b6294b5f888e
tags: ["MCP servers", "process monitoring", "memory usage", "discovery"]
timestamp: 2026-12-22T19:04:53.630123+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal command inventoried running MCP server processes and their memory footprint after a 20-second delay. The snapshot shows multiple instances of docmost-mcp, agentmemory, and redmine-mcp-server, plus heavyweight ollama_router (~1GB) and basic-memory (~162MB) processes, and socat proxies exposing docmost-mcp on port 9701 and zen-mcp-server on port 9703. This establishes a baseline of active MCP infrastructure and resource consumption.

## Facts
- Ran ps with 20-second sleep to capture MCP-related processes; exit code 0, duration 20609ms
- docmost-mcp (node /opt/mcp/docmost-mcp/build/index.js) running on PIDs 2981869, 2992062, 2993892 at ~106-108MB RSS
- agentmemory standalone.mjs running on PIDs 2981901, 2992050, 2993883, 2995085 at ~52-55MB RSS
- redmine-mcp-server via npx running on PIDs 2981933, 2992072, 2993924 at ~55-56MB RSS
- ollama_router server (PID 2987184) consuming ~1010904KB (~1GB) RSS via /opt/mcp/mcp-ollama-router/.venv/bin/python
- mcp-server-sequential-thinking (PID 2995629) at ~59472KB RSS via npx
- basic-memory (PID 3537089) at ~161908KB RSS via uv tools python
- socat listeners: PID 3852475 on TCP 9701 for docmost-mcp, PID 3852566 on TCP 9703 for zen-mcp-server

## Concepts
- MCP servers
- process monitoring
- memory usage

## Files
- `/opt/mcp/docmost-mcp/build/index.js`
- `/opt/mcp/agentmemory/dist/standalone.mjs`
- `/opt/mcp/mcp-ollama-router/.venv/bin/python`

_Importance: 4 · Confidence: 1_
