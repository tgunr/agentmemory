---
type: file_write
title: Write MCP probe script to /tmp/am_tools_probe.py
description: Python script that launches agentmemory standalone MCP server and lists available tools via JSON-RPC
resource: agentmemory://observation/obs_mtbklbxy_db57d71859e7
tags: ["MCP protocol", "JSON-RPC 2.0", "agentmemory", "subprocess stdio communication", "file_write"]
timestamp: 2026-08-27T13:40:13.364247+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

A Python probe script was written to /tmp/am_tools_probe.py that launches the agentmemory standalone MCP server as a subprocess, speaks JSON-RPC 2.0 over stdio to initialize the connection, sends the initialized notification, queries tools/list, and prints the discovered tool names before terminating the server. This is a diagnostic tool for inspecting MCP server capabilities.

## Facts
- Wrote 1645 bytes to /tmp/am_tools_probe.py (resolved to /private/tmp/am_tools_probe.py)
- Script spawns /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs as a subprocess with AGENTMEMORY_URL=http://localhost:3111
- Uses JSON-RPC 2.0 over stdio: sends initialize (protocolVersion 2024-11-05), notifications/initialized, and tools/list
- Prints tool count and up to 60 tool names, then terminates the server process
- File write verified, dirs created, lint status ok

## Concepts
- MCP protocol
- JSON-RPC 2.0
- agentmemory
- subprocess stdio communication

## Files
- `/private/tmp/am_tools_probe.py`

_Importance: 4 · Confidence: 1_
