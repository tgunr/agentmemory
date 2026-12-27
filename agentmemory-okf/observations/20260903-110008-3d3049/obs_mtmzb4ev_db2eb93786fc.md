---
type: CommandRun
title: Fetched BetterTouchTool status bar items documentation via MCP
description: POST to local MCP server running JavaScript to web-fetch Folivora docs
resource: agentmemory://observation/obs_mtmzb4ev_db2eb93786fc
tags: ["BetterTouchTool", "Custom Menubar Status Items", "MCP protocol", "JavaScript execution", "web fetch", "Benutzerdefinierte Menüleisten-Elemente", "commandrun"]
timestamp: 2026-09-04T13:17:39.221339+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server executing a JavaScript function that web-fetched the BetterTouchTool documentation page for status bar items. The page describes how to add custom icons to the macOS menubar, the three available types (static and scriptable via AppleScript/JavaScript or shell script), and how they can trigger actions or display context menus. The request completed successfully with exit code 0.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Tool invoked: run_javascript via tools/call (JSON-RPC 2.0, id 234)
- URL fetched: https://docs.folivora.ai/docs/other-triggers/statusbar-items
- Exit code: 0, no error returned
- Documentation covers three custom menubar status item types: Static, AppleScript/JavaScript (Scriptable), Shell Script (Scriptable)
- Custom items can trigger BTT actions or show a custom context menu on click/right-click

## Concepts
- BetterTouchTool
- Custom Menubar Status Items
- MCP protocol
- JavaScript execution
- web fetch
- Benutzerdefinierte Menüleisten-Elemente

## Files
- `https://docs.folivora.ai/docs/other-triggers/statusbar-items`

_Importance: 3 · Confidence: 1_
