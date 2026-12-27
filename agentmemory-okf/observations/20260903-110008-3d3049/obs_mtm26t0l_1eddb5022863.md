---
type: CommandRun
title: MCP screenshot capture via curl POST
description: Called tools/call screenshot on local MCP server at 127.0.0.1:64832
resource: agentmemory://observation/obs_mtm26t0l_1eddb5022863
tags: ["MCP protocol", "screenshot capture", "HTTP POST curl", "remote tool invocation", "commandrun"]
timestamp: 2026-09-03T21:50:30.499085+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST request was sent to a local MCP server on port 64832 to invoke the screenshot tool. The server successfully captured a screenshot of target 0 at 1920×540px resolution from a 5120×1440px screen, saving it to a temporary BTTScreenshots directory. The MCP response confirmed success with isError:false and id 92.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Tool invoked: screenshot with empty arguments
- Result: screenshot captured target 0, size 1920×540px, screen resolution 5120×1440px
- Saved to: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472230359.png
- Exit code: 0, isError: false, JSON-RPC id: 92

## Concepts
- MCP protocol
- screenshot capture
- HTTP POST curl
- remote tool invocation

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472230359.png`

_Importance: 4 · Confidence: 1_
