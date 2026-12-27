---
type: CommandRun
title: MCP screenshot capture via local HTTP endpoint
description: POST /mcp with JSON-RPC tools/call to screenshot tool
resource: agentmemory://observation/obs_mtm24fi6_bea343ea30c0
tags: ["MCP protocol", "JSON-RPC 2.0", "screenshot capture", "curl HTTP POST", "commandrun"]
timestamp: 2026-09-03T21:48:39.675558+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Executed a curl POST against a local MCP server on port 64832 to invoke the screenshot tool. The server returned a successful JSON-RPC 2.0 response containing image metadata (1920×540px capture on a 5120×1440px screen) and the path to the saved temporary screenshot file.

## Facts
- MCP server running at http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called method: tools/call with name "screenshot", empty arguments
- Result: screenshot captured target 0, image size 1920×540px on screen 5120×1440px
- Image saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472119444.png
- Click coordinates auto-scaled from image to screen size
- JSON-RPC 2.0 response id 87, isError false

## Concepts
- MCP protocol
- JSON-RPC 2.0
- screenshot capture
- curl HTTP POST

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472119444.png`

_Importance: 4 · Confidence: 1_
