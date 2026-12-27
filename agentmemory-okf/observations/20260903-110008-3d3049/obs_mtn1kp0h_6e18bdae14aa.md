---
type: CommandRun
title: Screenshot captured via local MCP tool call
description: Terminal curl POST to http://127.0.0.1:64832/mcp invoking screenshot tool
resource: agentmemory://observation/obs_mtn1kp0h_6e18bdae14aa
tags: ["MCP protocol", "JSON-RPC", "screenshot capture", "terminal command", "commandrun"]
timestamp: 2026-09-04T14:21:05.055226+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal curl command sent a JSON-RPC tools/call request to a local MCP server on port 64832, invoking the screenshot tool. The server responded successfully with metadata about a captured screenshot (1920×540px view of a 5120×1440px screen) saved to a temporary file under BTTScreenshots, and noted that click coordinates will be auto-scaled.

## Facts
- Command used curl to POST a JSON-RPC 2.0 tools/call request to http://127.0.0.1:64832/mcp with method tools/call and params name screenshot
- Request id was 400; arguments were empty
- Server returned isError:false with text content reporting screenshot target 0, image size 1920×540px on a 5120×1440px screen
- Screenshot saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788531664957.png
- Click coordinates from the image will be auto-scaled to screen size; exit code 0

## Concepts
- MCP protocol
- JSON-RPC
- screenshot capture
- terminal command

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788531664957.png`

_Importance: 3 · Confidence: 1_
