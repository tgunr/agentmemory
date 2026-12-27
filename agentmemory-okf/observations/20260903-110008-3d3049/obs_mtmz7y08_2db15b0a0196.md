---
type: CommandRun
title: MCP screenshot capture via JSON-RPC POST
description: curl command to localhost MCP server captured a screen screenshot
resource: agentmemory://observation/obs_mtmz7y08_2db15b0a0196
tags: ["MCP protocol", "JSON-RPC", "screenshot capture", "API automation", "commandrun"]
timestamp: 2026-09-04T13:15:10.945680+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command used curl to send a JSON-RPC 2.0 request to a local MCP server, invoking the screenshot tool. The server responded successfully with a captured screenshot saved to a temporary BTTScreenshots directory, noting that click coordinates from the image will be auto-scaled to screen resolution.

## Facts
- Executed curl POST to http://127.0.0.1:64832/mcp with MCP session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called JSON-RPC method tools/call with tool name screenshot and empty arguments
- Screenshot captured successfully: target 0, image size 1920x540px, screen size 5120x1440px
- Screenshot saved to /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527710756.png
- Command exit code was 0, no error

## Concepts
- MCP protocol
- JSON-RPC
- screenshot capture
- API automation

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788527710756.png`

_Importance: 3 · Confidence: 1_
