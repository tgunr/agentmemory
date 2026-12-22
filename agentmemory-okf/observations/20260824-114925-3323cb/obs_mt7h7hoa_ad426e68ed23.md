---
type: CommandRun
title: Ran computer-use doctor and desktop-commander MCP health check
description: Post-tool-call diagnostic via mcp__desktop_commander__start_process (PID 93750, zsh)
resource: agentmemory://observation/obs_mt7h7hoa_ad426e68ed23
tags: ["cua-driver", "desktop-commander MCP", "MCP stdio transport", "TCC accessibility", "ScreenCaptureKit", "health check", "commandrun"]
timestamp: 2026-08-24T16:54:24.056321+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

A diagnostic shell process was started to verify the local computer-use agent stack. The cua-driver health report shows version 0.21.0 is fully operational on macOS 27.0 arm64 with required TCC permissions granted, though direct ScreenCaptureKit capability was not probed. The desktop-commander MCP server also passed its connection test, discovering 26 tools over stdio/npx transport.

## Facts
- cua-driver 0.21.0 binary at /Users/davec/.local/bin/cua-driver, bundle com.trycua.driver at /Applications/CuaDriver.app/Contents/MacOS/cua-driver
- Platform: macOS 27.0 (arm64); accessibility and screen recording TCC granted; AX trusted and reachable
- ScreenCaptureKit readiness not probed because health_report is read-only; `cua-driver permissions grant` suggested
- desktop-commander MCP connected via stdio → npx with no auth in 2092ms; 26 tools discovered
- Discovered tools include get_config, set_config_value, read_file, read_multiple_files, write_file, write_pdf, create_directory, list_directory, move_file, start_search, get_more_search_results, stop_search

## Concepts
- cua-driver
- desktop-commander MCP
- MCP stdio transport
- TCC accessibility
- ScreenCaptureKit
- health check

## Files
- `/Users/davec/.local/bin/cua-driver`
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 3 · Confidence: 1_
