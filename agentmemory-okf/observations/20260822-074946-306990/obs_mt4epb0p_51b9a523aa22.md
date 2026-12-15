---
type: CommandRun
title: Smoke test basic-memory MCP server
description: Verifying MCP server initialization via stdio
resource: agentmemory://observation/obs_mt4epb0p_51b9a523aa22
tags: ["Model Context Protocol", "MCP", "JSON-RPC", "FastMCP", "stdio transport", "commandrun"]
timestamp: 2026-08-22T13:20:57.862569+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The user ran a smoke test to ensure the basic-memory MCP server responds correctly to an initialize request. The server started successfully using FastMCP, though an update for the framework was flagged.

## Facts
- Executed initialize request via JSON-RPC 2.0 to basic-memory MCP
- Server version: Basic Memory 3.3.1 (FastMCP 3.3.1)
- Binary location: /Users/davec/.local/bin/basic-memory
- FastMCP update available: 3.4.7

## Concepts
- Model Context Protocol
- MCP
- JSON-RPC
- FastMCP
- stdio transport

## Files
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
