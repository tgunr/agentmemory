---
type: CommandRun
title: Fetched BetterTouchTool trigger definitions via local MCP server
description: POST /mcp with web_fetch tool; saved result to /tmp/trigdef.json
resource: agentmemory://observation/obs_mtm2bs1o_3b64c16ef8e5
tags: ["MCP protocol", "BetterTouchTool trigger definitions", "BTTTriggerConfig", "web_fetch tool", "JSON-RPC", "commandrun"]
timestamp: 2026-09-03T21:54:22.491708+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command used curl to send a JSON-RPC tools/call request to a local MCP server, invoking web_fetch to retrieve BetterTouchTool trigger definition documentation. The result was written to /tmp/trigdef.json and parsed to display details for trigger types around 681, revealing shell script and AppleScript menu bar icon triggers along with other trigger classes like variable changes and OSC messages.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Called web_fetch tool for URL https://docs.folivora.ai/docs/json/trigger-definitions
- Response saved to /tmp/trigdef.json; content section printed around trigger type 681
- Trigger type 681 = Menu Bar Icon (Shell Script content); uses BTTTouchBarShellScriptString
- Trigger type 680 = Menu Bar Icon (AppleScript content); uses BTTTouchBarAppleScriptString
- Trigger type 674 = Menu Bar Icon; example config uses SF Symbol star.fill, 18x18 icon, onlyShowIcon=1
- Trigger type 803 = Always Hidden Status Item; runs actions without showing an icon
- Trigger type 789 = Variable Value Changed; watches variable via BTTAdditionalConfiguration
- Trigger type 850 = OSC Message Received; listens on default 127.0.0.1:8000 when enabled

## Concepts
- MCP protocol
- BetterTouchTool trigger definitions
- BTTTriggerConfig
- web_fetch tool
- JSON-RPC

## Files
- `/tmp/trigdef.json`

_Importance: 4 · Confidence: 1_
