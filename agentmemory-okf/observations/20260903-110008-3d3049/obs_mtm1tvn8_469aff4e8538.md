---
type: CommandRun
title: Captured BetterTouchTool screenshot via MCP
description: Terminal curl invoked screenshot tool and saved JSON response
resource: agentmemory://observation/obs_mtm1tvn8_469aff4e8538
tags: ["BetterTouchTool MCP", "screenshot capture", "commandrun"]
timestamp: 2026-09-03T21:40:27.375308+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

The screenshot tool call succeeded with no error. It captured screen 0 at 1920x540 pixels and returned the temporary PNG path for subsequent coordinate-based interaction.

## Facts
- Command sent JSON-RPC tools/call request with method "screenshot" to http://127.0.0.1:64832/mcp
- Response saved to /tmp/btt_screenshot_resp.json and was 368 bytes
- Screenshot target 0 produced a 1920x540 image from a 5120x1440 screen
- Click coordinates from the screenshot are auto-scaled to screen size
- Screenshot file path: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788471626937.png

## Concepts
- BetterTouchTool MCP
- screenshot capture

## Files
- `/tmp/btt_screenshot_resp.json`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788471626937.png`

_Importance: 2 · Confidence: 1_
