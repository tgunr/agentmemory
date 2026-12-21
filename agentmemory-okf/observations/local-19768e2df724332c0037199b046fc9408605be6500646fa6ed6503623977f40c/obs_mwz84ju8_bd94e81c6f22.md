---
type: FileRead
title: Read electron browser-windows.ts URL builder
description: post_tool_call hook output for read_file on /Users/davec/.hermes/hermes-agent/apps/desktop/electron/browser-windows.ts
resource: agentmemory://observation/obs_mwz84ju8_bd94e81c6f22
tags: ["Electron renderer URL construction", "HashRouter query-before-hash contract", "popped-out browser windows", "fileread"]
timestamp: 2026-11-27T16:56:50.288976+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 4
confidence: 1
---
# Summary

Read the browser-windows.ts module which defines constants and a URL builder for popped-out Electron browser windows. The key contract is that ?win=browser must appear in the search string before the # hash so HashRouter does not swallow it. This matters for understanding how tabbed browser windows are constructed and docked.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/browser-windows.ts
- File size: 1203 bytes, 31 lines, not truncated, not binary
- Exports BROWSER_WINDOW_WIDTH=960, BROWSER_WINDOW_HEIGHT=720, BROWSER_WINDOW_MIN_WIDTH=480, BROWSER_WINDOW_MIN_HEIGHT=400
- buildBrowserWindowUrl constructs renderer URLs with ?win=browser query before #/ hash to satisfy HashRouter contract
- Function accepts tabId (null|string|undefined) and optional devServer/rendererIndexPath options
- Tool call succeeded in 16ms with no error

## Concepts
- Electron renderer URL construction
- HashRouter query-before-hash contract
- popped-out browser windows

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/browser-windows.ts`

_Importance: 4 · Confidence: 1_
