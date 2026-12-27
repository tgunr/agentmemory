---
type: FileRead
title: Viewed BetterTouchTool (BTT) skill documentation
description: skill_view tool retrieved full BTT integration skill content
resource: agentmemory://observation/obs_mtm2cnsv_ffbc62251741
tags: ["BetterTouchTool", "MCP server", "macOS automation", "defaults write", "BTT AI assistant", "fileread"]
timestamp: 2026-09-03T21:55:03.613493+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete BetterTouchTool integration documentation, describing BTT's MCP server, AI assistant configuration, trigger/action management, and data file locations. Key details include how to enable the external MCP server via macOS defaults (noting the Standapp vs Setapp bundle identifier pitfall), verify the server with curl, and make sessionful tool calls for assistant persistence. This matters because BTT's MCP server is disabled by default and requires manual defaults configuration before Hermes can connect.

## Facts
- Skill name: bettertouchtool, category: apple, version: 1
- Tags: btt, macos, automation, mcp, desktop-control
- BTT MCP server default endpoint: http://127.0.0.1:64832/mcp
- MCP server is off by default; enabled via defaults keys on the active BTT bundle
- Standalone bundle: com.hegenberg.BetterTouchTool; Setapp bundle: com.hegenberg.bettertouchtool-setapp (different domain)
- BTT data stored in SQLite DB + plists at ~/Library/Application Support/BetterTouchTool/
- Sessionful MCP calls required for activate_btt_assistant persistence; Mcp-Session-Id captured from initialize response headers
- Authoritative MCP enablement reference: references/mcp-server-enablement.md

## Concepts
- BetterTouchTool
- MCP server
- macOS automation
- defaults write
- BTT AI assistant

## Files
- `references/mcp-server-enablement.md`

_Importance: 5 · Confidence: 1_
