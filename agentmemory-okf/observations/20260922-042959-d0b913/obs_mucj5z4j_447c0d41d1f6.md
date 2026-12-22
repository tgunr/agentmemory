---
type: CommandRun
title: Located Warp and OpenWarp log files
description: Terminal search for warp-related logs across Library directories
resource: agentmemory://observation/obs_mucj5z4j_447c0d41d1f6
tags: ["log file discovery", "warp terminal logs", "openwarp logs", "MCP session logs", "commandrun"]
timestamp: 2026-09-22T10:27:45.807298+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to locate Warp and OpenWarp log files by listing ~/Library/Logs filtered for warp/openwarp, listing recent .log files, and finding logs under the OpenWarp Application Support directory. The search successfully identified active and rotated log files for both openwarp and warp, plus multiple MCP session logs stored in the Application Support mcp subdirectory.

## Facts
- Command searched ~/Library/Logs for warp/openwarp logs and found openwarp.log (133,961 bytes, Sep 22 05:24) as the most recent OpenWarp log
- Other OpenWarp logs include openwarp.log.old.0 through old.4 and openwarp.prompt_chips.log (682,392 bytes)
- Warp logs found include warp.log (1,394,121 bytes, Aug 23), warp.prompt_chips.log, warp-oss.log (533,304 bytes), and multiple rotated versions
- Application Support directory contains MCP log files at ~/Library/Application Support/dev.openwarp.OpenWarp/mcp/ with UUID-named .log files
- find output for /tmp and Application Support was truncated in the tool result

## Concepts
- log file discovery
- warp terminal logs
- openwarp logs
- MCP session logs

## Files
- `/Users/davec/Library/Logs/openwarp.log`
- `/Users/davec/Library/Logs/warp.log`
- `/Users/davec/Library/Logs/warp-oss.log`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/mcp/`

_Importance: 4 · Confidence: 1_
