---
type: discovery
title: List BTT Assistants via MCP
description: Querying Model Context Protocol server for available AI assistants
resource: agentmemory://observation/obs_mtlrmw9b_f3392c6e3cf3
tags: ["Model Context Protocol", "MCP", "JSON-RPC", "AI Assistant Configuration", "BetterTouchTool", "discovery"]
timestamp: 2026-09-03T16:55:05.414461+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The agent successfully established an MCP session and called the 'list_btt_assistants' tool. This revealed the available specialized AI assistants, specifically the BetterTouchTool AI Config Assistant which is configured for BTT configuration tasks.

## Facts
- Connected to MCP server at http://127.0.0.1:64832/mcp
- Discovered 3 assistants: 'New AI Assistant', 'BetterTouchTool AI Config Assistant', and 'Kilo'
- 'BetterTouchTool AI Config Assistant' uses model 'kilo-auto/free' and supports session activation
- Assistant 'BetterTouchTool AI Config Assistant' has specific skills: 'btt-config', 'floating-menu-creator', 'plugin-editor', 'plugin-creator'

## Concepts
- Model Context Protocol
- MCP
- JSON-RPC
- AI Assistant Configuration
- BetterTouchTool

_Importance: 5 · Confidence: 1_
