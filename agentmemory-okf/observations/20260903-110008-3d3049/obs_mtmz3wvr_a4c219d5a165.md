---
type: CommandRun
title: MCP screenshot capture via localhost API
description: POST /mcp with JSON-RPC tools/call method
resource: agentmemory://observation/obs_mtmz3wvr_a4c219d5a165
tags: ["MCP protocol", "JSON-RPC", "screenshot capture", "commandrun"]
timestamp: 2026-09-04T13:12:02.868451+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command was executed to call the screenshot tool on a local MCP server via JSON-RPC. The server returned a successful result with the screenshot file path and dimensions, confirming the MCP tool interface is operational.

## Facts
- MCP server running on http://127.0.0.1:64832/mcp
- Session ID: [REDACTED]
- Called tools/call with method screenshot and empty arguments
- Screenshot captured at target 0, size 1920×540px (screen: 5120×1440px)
- Image saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527522642.png
- Click coordinates auto-scaled to screen size
- JSON-RPC 2.0 response, id 223, exit code 0

## Concepts
- MCP protocol
- JSON-RPC
- screenshot capture

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527522642.png`

_Importance: 5 · Confidence: 1_
