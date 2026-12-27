---
type: CommandRun
title: MCP screenshot tool invoked via curl
description: Terminal command called screenshot on local MCP server at port 64832
resource: agentmemory://observation/obs_mtmyl1jc_1306a3d48b3c
tags: ["MCP protocol", "JSON-RPC", "screenshot capture", "curl HTTP POST", "commandrun"]
timestamp: 2026-09-04T12:57:22.433080+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command invoked the screenshot tool on a local MCP server via JSON-RPC POST. The server returned a successful result with the screenshot saved to a temporary file under BTTScreenshots. The captured image is 1920×540px on a 5120×1440px screen.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID used: [REDACTED]
- JSON-RPC method: tools/call with name "screenshot", id 212
- Screenshot captured target 0, image size 1920×540px, screen 5120×1440px
- Saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788526642307.png
- Command exit code 0, no error returned

## Concepts
- MCP protocol
- JSON-RPC
- screenshot capture
- curl HTTP POST

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788526642307.png`

_Importance: 4 · Confidence: 1_
