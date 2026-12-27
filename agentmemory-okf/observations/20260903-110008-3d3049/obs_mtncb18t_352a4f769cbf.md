---
type: CommandRun
title: MCP screenshot tool invoked via curl
description: Terminal command called tools/call screenshot on local MCP server
resource: agentmemory://observation/obs_mtncb18t_352a4f769cbf
tags: ["MCP (Model Context Protocol)", "JSON-RPC 2.0", "screenshot capture", "curl HTTP POST", "commandrun"]
timestamp: 2026-09-04T19:21:30.122726+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command used curl to send a JSON-RPC 2.0 tools/call request to a local MCP server, invoking the screenshot tool. The server successfully captured a screenshot of target 0 and returned the image file path, click coordinate scaling info, and dimensions. This demonstrates direct MCP protocol interaction via HTTP POST.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp with headers Mcp-Session-Id and Content-Type: application/json
- JSON-RPC method: tools/call, id 500, tool name: screenshot, empty arguments
- Result: screenshot captured at 1920×540px from screen 5120×1440px, isError: false
- Screenshot saved to: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788549689923.png
- Exit code 0, no error reported

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC 2.0
- screenshot capture
- curl HTTP POST

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788549689923.png`

_Importance: 4 · Confidence: 1_
