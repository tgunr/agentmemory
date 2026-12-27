---
type: CommandRun
title: MCP screenshot capture via local JSON-RPC endpoint
description: curl POST to http://127.0.0.1:64832/mcp invoking the screenshot tool
resource: agentmemory://observation/obs_mtmyz2tw_edf94406cc65
tags: ["MCP protocol", "JSON-RPC", "screenshot capture", "curl HTTP request", "commandrun"]
timestamp: 2026-09-04T13:08:17.297103+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A screenshot was captured through an MCP JSON-RPC call to a local server on port 64832. The curl request invoked the screenshot tool with an authenticated session ID and returned a 1920×540px image file, noting that coordinates are auto-scaled to the full 5120×1440px screen. The command completed successfully with no errors.

## Facts
- Executed sleep 5 then a curl POST to the MCP server at 127.0.0.1:64832/mcp
- Request used JSON-RPC 2.0 with id 220, method tools/call, tool name screenshot, empty arguments
- Included Mcp-Session-Id header with a session UUID
- Response: screenshot captured target 0, image size 1920×540px, screen size 5120×1440px
- Click coordinates auto-scaled to screen size; saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527297216.png
- isError false, exit_code 0, no error output

## Concepts
- MCP protocol
- JSON-RPC
- screenshot capture
- curl HTTP request

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527297216.png`

_Importance: 5 · Confidence: 1_
