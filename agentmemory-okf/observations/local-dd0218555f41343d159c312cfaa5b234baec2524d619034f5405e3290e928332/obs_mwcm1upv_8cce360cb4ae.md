---
type: CommandRun
title: Probe BetterTouchTool MCP server on port 64832
description: Verify BTT MCP endpoint via JSON-RPC initialize handshake
resource: agentmemory://observation/obs_mwcm1upv_8cce360cb4ae
tags: ["MCP protocol", "JSON-RPC initialize handshake", "BetterTouchTool", "lsof port inspection", "curl HTTP probing", "本地MCP服务检测", "commandrun"]
timestamp: 2026-11-11T21:07:56.992223+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 6
confidence: 1
---
# Summary

The command inspected listening sockets on ports 64832 and 8002, confirming BetterTouchTool (PID 3550) owns both. It then sent a JSON-RPC initialize request to the /mcp endpoint on 64832 and received a valid 200 response with a session ID, revealing the server's name, version 2.0, MCP protocol 2025-06-18, and usage instructions. This confirms the BTT MCP server is reachable and ready for tool calls.

## Facts
- Process "BetterTou" (PID 3550, user davec) listens on 127.0.0.1:64832 and 127.0.0.1:8002
- POST to http://127.0.0.1:64832/mcp returned HTTP 200 with Content-Type application/json
- Response header Mcp-Session-Id: 32362959-BA0E-4F86-B6BC-20B5B2CEA24A
- serverInfo name is BetterTouchTool, version 2.0
- protocolVersion 2025-06-18; capabilities include tools.listChanged and prompts.listChanged
- Instructions: start with list_btt_skills, then activate_btt_skills (btt-config), refresh tools/list
- Accept header included application/json, text/event-stream; timeout 5s; exit code 0

## Concepts
- MCP protocol
- JSON-RPC initialize handshake
- BetterTouchTool
- lsof port inspection
- curl HTTP probing
- 本地MCP服务检测

_Importance: 6 · Confidence: 1_
