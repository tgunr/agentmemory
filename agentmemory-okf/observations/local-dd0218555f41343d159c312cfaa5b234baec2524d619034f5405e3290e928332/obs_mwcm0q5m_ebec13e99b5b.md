---
type: CommandRun
title: Reverse engineer BTT for MCP integration
description: Inspecting BetterTouchTool internals for MCP server patterns
resource: agentmemory://observation/obs_mwcm0q5m_ebec13e99b5b
tags: ["Model Context Protocol (MCP)", "Reverse Engineering", "Binary String Analysis", "Local HTTP Server", "macOS Application Bundle", "commandrun"]
timestamp: 2026-11-11T21:07:04.420881+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 7
confidence: 1
---
# Summary

The user performed a deep inspection of the BetterTouchTool application bundle to identify Model Context Protocol (MCP) implementation details. The discovery of explicit MCP server symbols and local HTTP endpoints suggests BTT has native or semi-native MCP capabilities that can be leveraged.

## Facts
- BetterTouchTool contains a binary 'bttcli' in SharedSupport/bin
- Strings analysis reveals extensive 'mcp' related symbols: MCPServerConfig, MCPServerManager, MCPServerStatus
- Found local endpoint patterns: http://127.0.0.1:64832/mcp
- Found specific MCP function signatures: mcp_call, mcp_get, mcp_list, mcp_approval_request, mcp__shell__shell_execute
- Found HTTP endpoint pattern: http://127.0.0.1:1234/v1/chat/completions

## Concepts
- Model Context Protocol (MCP)
- Reverse Engineering
- Binary String Analysis
- Local HTTP Server
- macOS Application Bundle

## Files
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`
- `/Applications/Setapp/BetterTouchTool.app/Contents/SharedSupport/bin/bttcli`

_Importance: 7 · Confidence: 1_
