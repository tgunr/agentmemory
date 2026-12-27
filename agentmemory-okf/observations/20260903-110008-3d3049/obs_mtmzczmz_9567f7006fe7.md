---
type: CommandRun
title: Screenshot captured via MCP server
description: curl POST to localhost:64832/mcp invoking tools/call screenshot
resource: agentmemory://observation/obs_mtmzczmz_9567f7006fe7
tags: ["MCP server", "screenshot tool", "JSON-RPC", "API automation", "commandrun"]
timestamp: 2026-09-04T13:19:06.343379+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST request was sent to a local MCP server on port 64832 using JSON-RPC 2.0 to invoke the screenshot tool. The server successfully captured a screenshot of target 0 at 1920×540px resolution from a 5120×1440px screen, saving it to a temporary file under BTTScreenshots. Click coordinates from the image will be auto-scaled to the full screen size.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Method: tools/call with name "screenshot", empty arguments
- Result: isError=false, exit_code=0
- Captured image size: 1920×540px (target: 0)
- Screen size: 5120×1440px
- Click coordinates auto-scaled to screen size
- Saved to: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527946145.png

## Concepts
- MCP server
- screenshot tool
- JSON-RPC
- API automation

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527946145.png`

_Importance: 4 · Confidence: 1_
