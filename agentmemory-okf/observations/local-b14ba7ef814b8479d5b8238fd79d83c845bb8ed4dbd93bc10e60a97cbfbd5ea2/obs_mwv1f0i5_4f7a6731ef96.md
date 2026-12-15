---
type: CommandRun
title: Inspect agentmemory CLI help
description: Checking available commands and compression options
resource: agentmemory://observation/obs_mwv1f0i5_4f7a6731ef96
tags: ["CLI interface", "memory compression", "MCP shim", "agent integration", "commandrun"]
timestamp: 2026-11-24T18:37:56.429975+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The user ran the agentmemory CLI help command to understand its interface and specifically to investigate the compression functionality. This reveals the tool's ability to manage persistent memory for various AI agents and its diagnostic capabilities.

## Facts
- The CLI is located at /Users/davec/MCP_Local/agentmemory/dist/cli.mjs
- Supported commands include init, connect, status, doctor, remove, demo, upgrade, stop, mcp, capture, compression, and graph-index
- The 'compression' command allows inspecting pending/failed observations with scope selection via --session, --project, or --agent-id
- The 'mcp' command starts a standalone MCP shim with REST available at :3111

## Concepts
- CLI interface
- memory compression
- MCP shim
- agent integration

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/cli.mjs`

_Importance: 3 · Confidence: 1_
