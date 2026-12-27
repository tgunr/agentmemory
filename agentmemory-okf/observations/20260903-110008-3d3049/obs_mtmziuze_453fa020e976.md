---
type: CommandRun
title: MCP tools/list invoked via curl to localhost:64832
description: Posted JSON-RPC tools/list request to local MCP server with session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmziuze_453fa020e976
tags: ["MCP (Model Context Protocol)", "tools/list", "localhost API", "pipe to interpreter security", "commandrun"]
timestamp: 2026-09-04T13:23:40.190663+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command used curl to send a JSON-RPC tools/list request to a local MCP server on port 64832, piping the response through python3 to extract and print tool names. The server exposes 47 tools spanning BetterTouchTool automation, background agent control, memory functions, web access, and general capabilities like computer_use_preview and agent. The command was security-flagged for piping downloaded content directly to an interpreter but was auto-approved.

## Facts
- Endpoint: http://127.0.0.1:64832/mcp
- Header: Mcp-Session-Id: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Method: tools/list, JSON-RPC 2.0, id 262
- Returned 47 tool names including list_btt_assistants, screenshot, background_click, computer_use_preview, web_fetch, web_search, memory_save, sequential_thinking, agent, think
- Command was flagged [HIGH] by security scan for piping curl output to python3 and auto-approved by smart approval
- Exit code 0, no error output

## Concepts
- MCP (Model Context Protocol)
- tools/list
- localhost API
- pipe to interpreter security

_Importance: 4 · Confidence: 1_
