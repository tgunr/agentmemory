---
type: CommandRun
title: MCP screenshot tool invoked via curl
description: POST /mcp with Mcp-Session-Id header to capture screenshot
resource: agentmemory://observation/obs_mtmydazn_941dd0747be9
tags: ["MCP protocol", "tools/call", "screenshot capture", "JSON-RPC", "commandrun"]
timestamp: 2026-09-04T12:51:21.439337+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A shell command waited 35 seconds then sent a JSON-RPC 2.0 POST to a local MCP server on port 64832, invoking the screenshot tool via a session ID. The server successfully returned a screenshot image with dimensions and a file path in BTTScreenshots temp directory.

## Facts
- Command: sleep 35 then curl POST to http://127.0.0.1:64832/mcp
- Headers: Mcp-Session-Id: 8372295C-0BBD-4C82-8381-A49E9DACC0BA, Content-Type: application/json
- Method: tools/call with name=screenshot, id=202
- Result: screenshot captured (target 0), image 1920×540px, screen 5120×1440px
- Output file: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788526281280.png
- Exit code 0, no error

## Concepts
- MCP protocol
- tools/call
- screenshot capture
- JSON-RPC

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788526281280.png`

_Importance: 5 · Confidence: 1_
