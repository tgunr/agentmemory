---
type: CommandRun
title: Located OpenWarp log files and open log handles
description: Terminal search for OpenWarp/Warp logs across Library directories and lsof for PID 86074
resource: agentmemory://observation/obs_mucwa8cl_69e6b15a2598
tags: ["OpenWarp log files", "macOS Application Support directory", "lsof open file descriptors", "MCP log files", "commandrun"]
timestamp: 2026-09-22T16:34:59.390187+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A terminal command searched standard macOS log and application support locations for OpenWarp/Warp artifacts and inspected open file descriptors for process 86074. The search confirmed active logging at ~/Library/Logs/openwarp.log with several rotated files, identified SQLite state files under dev.openwarp.OpenWarp, and revealed that the running process holds open the main OpenWarp log plus multiple MCP (Model Context Protocol) log files with UUID-based names. This matters for debugging or log collection targeting the OpenWarp desktop application.

## Facts
- Active OpenWarp log at ~/Library/Logs/openwarp.log (3.27 MB, Sep 22 11:06) with rotations openwarp.log.old.0 through .old.4
- Additional warp logs present: warp.log (1.39 MB), warp-oss.log (533 KB), and prompt_chips.log variants
- OpenWarp Application Support at ~/Library/Application Support/dev.openwarp.OpenWarp/ contains warp.sqlite, warp.sqlite-wal, warp.sqlite-shm, and .openwarp-app-group-sqlite-migrated
- Process 86074 has open log handles including /Users/davec/Library/Logs/openwarp.log and multiple MCP log files under dev.openwarp.OpenWarp/mcp/ with UUID filenames
- Other Warp app support directories found: dev.zap.Zap and dev.warp.Warp-Stable

## Concepts
- OpenWarp log files
- macOS Application Support directory
- lsof open file descriptors
- MCP log files

## Files
- `/Users/davec/Library/Logs/openwarp.log`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/mcp/`

_Importance: 5 · Confidence: 1_
