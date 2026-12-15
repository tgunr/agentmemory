---
type: CommandRun
title: List running servers and MCP processes
description: Checking system processes for active servers and MCP connections
resource: agentmemory://observation/obs_mvwoqduy_9ccee13e429c
tags: ["MCP server", "process monitoring", "redis-server", "uvicorn", "commandrun"]
timestamp: 2026-10-31T17:38:41.958699+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

The user executed a ps command to identify active server processes and Model Context Protocol (MCP) instances. This provides visibility into the local development environment, including active databases, AI model servers, and various MCP tool servers.

## Facts
- Redis server running on 127.0.0.1:6379
- Memory server running via uvicorn on port 5001
- Ollama server is active
- Multiple MCP servers are running via npx/npm, including brave-search, sequential-thinking, memory, puppeteer, and redmine-mcp-server
- imcp-server and smithery/cli processes detected

## Concepts
- MCP server
- process monitoring
- redis-server
- uvicorn

## Files
- `/Users/davec/.venvs/memory-server/bin/python3`

_Importance: 3 · Confidence: 1_
