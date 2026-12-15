---
type: CommandRun
title: Test hermes mcp agentmemory tool
description: Verification of agentmemory MCP server connectivity and tool availability
resource: agentmemory://observation/obs_muygf1nl_a8ff8c6c3300
tags: ["MCP (Model Context Protocol)", "agent memory", "semantic search", "stdio transport", "memory management", "commandrun"]
timestamp: 2026-10-07T18:41:46.015212+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 6
confidence: 1
---
# Summary

Ran a test command to verify the agentmemory MCP server. The server connected successfully via stdio and exposed 53 tools designed for semantic memory management, pattern detection, and session history. The command failed with exit code 1 because the ollama-pull.log file was missing, but the MCP test itself was successful.

## Facts
- Transport protocol: stdio
- MCP Server Path: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Connection latency: 458ms
- Total tools discovered: 53
- Key tools include: memory_recall, memory_save, memory_smart_search, memory_relations, and memory_timeline

## Concepts
- MCP (Model Context Protocol)
- agent memory
- semantic search
- stdio transport
- memory management

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 6 · Confidence: 1_
