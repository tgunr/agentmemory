---
type: CommandRun
title: MCP screenshot tool invoked via curl
description: Screenshot captured via MCP session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzg0q5_4fb2e3c4de39
tags: ["MCP protocol", "screenshot capture", "JSON-RPC", "curl HTTP request", "commandrun"]
timestamp: 2026-09-04T13:21:27.719240+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command invoked the MCP screenshot tool over HTTP using JSON-RPC 2.0. The server successfully captured target 0 at 1920×540px on a 5120×1440px ultrawide screen and saved the PNG to the system temp folder under BTTScreenshots. Click coordinates from the image will be auto-scaled to screen size.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Tool called: screenshot via JSON-RPC method tools/call, id 260
- Result: isError=false, screenshot target 0 captured
- Image size: 1920×540px capture, screen resolution 5120×1440px
- Output file: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788528087499.png
- Exit code 0, no error

## Concepts
- MCP protocol
- screenshot capture
- JSON-RPC
- curl HTTP request

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788528087499.png`

_Importance: 4 · Confidence: 1_
